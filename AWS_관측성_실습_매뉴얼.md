# AWS 배포 서비스 관측성과 비용 알림 실습 매뉴얼

작성 기준: 2026년 12월 1일. 첨부한 수업 대시보드처럼 서버 상태, 요청, 오류를 한 화면에서 보고 이메일로 장애를 알 수 있게 만든다. AWS 콘솔 메뉴 이름은 바뀔 수 있으므로 서비스 이름과 지표 이름을 함께 확인한다.

**진행 순서: 비용 예산 → 기존 배포 확인 → 로그 수집 → 요청 ID 추적 → 지표 필터 → SNS → 경보 → 대시보드 → 동작 검증 → 자원 정리.** 처음에는 로그 조회, 오류 경보 하나, 작은 대시보드 하나만 완성해도 충분하다.

이 문서의 명령은 나중에 직접 실행하는 예제다. AWS 자원을 만들거나 계정 설정을 변경하지는 않았다. 콘솔 작업과 Windows PowerShell 명령을 기준으로 하며, EC2 내부 명령만 Linux Bash로 표시했다.

## 1 무엇을 만들면 되는가

| 만들 것 | 역할 | 완료 기준 |
| --- | --- | --- |
| CloudWatch Logs | 서버 두 개의 로그를 모으는 장소 | 테스트 요청 후 두 서버 로그가 보인다 |
| X-Request-ID 전파 | 같은 요청이 서버 사이를 이동하는 흐름 연결 | ID 하나로 Spring과 AI 서버 기록을 찾는다 |
| 지표 필터 | 로그를 숫자로 바꾸기 | 채팅 한 번에 ChatRequests가 1 증가한다 |
| CloudWatch Alarm | 정한 조건에 따라 이상 상태 판단 | 오류 발생 시 OK에서 ALARM으로 바뀐다 |
| SNS 이메일 구독 | 경보를 내 이메일로 전달 | 테스트 메시지와 경보 이메일을 받는다 |
| CloudWatch Dashboard | 주요 상태를 한 화면에서 확인 | 아래 여섯 위젯이 실제 요청에 반응한다 |
| AWS Budgets | 비용이 정한 수준에 도달하면 알림 | 예산과 수신 이메일을 저장한다 |

Prometheus와 비교하면 CloudWatch Metrics가 지표 저장과 조회, CloudWatch Dashboard가 시각화, Alarm과 SNS가 경보 판단과 전달을 담당한다. 로그는 CloudWatch Logs에 별도로 저장한다.

### 사진의 여섯 위젯

| 위치 | 표시 내용 | 데이터 출처 |
| --- | --- | --- |
| 왼쪽 위 | CPU와 메모리 사용률 | ECS 서비스 지표 |
| 오른쪽 위 | 분당 요청 수와 서버 5XX | ALB 지표 |
| 왼쪽 가운데 | 응답 시간 p50과 p95 | ALB TargetResponseTime |
| 오른쪽 가운데 | DB CPU와 연결 수 | RDS 지표 |
| 왼쪽 아래 | 채팅 요청 수와 오류 로그 수 | 애플리케이션 로그의 지표 필터 |
| 오른쪽 아래 | 최근 채팅 요청 목록 | Logs Insights 쿼리 |

사진의 ECS CPU·메모리는 기본 지표를 사용하면 **서비스에 속한 태스크의 집계**다. 개별 컨테이너 지표를 보고 싶다면 Container Insights 같은 추가 구성이 필요하다. 첫 실습은 서비스 지표로 진행한다. [ECS 서비스 지표](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/service_utilization.html)

## 2 배포 방식과 준비 사항

### ECS Fargate로 배포했다면

사진과 가장 가까운 경로다. 이미 만든 ECS 서비스, ALB, RDS를 사용한다. 이 문서는 그 배포에 관측성을 추가하는 절차다.

현재 작업 폴더에 있는 수업 자료도 이 구조다. 배포 자체를 아직 하지 않았다면 수업의 기존 Phase 2 배포 가이드 `HOWTO-PHASE-2.md`를(로컬 수업 폴더 `10_aws_cloud/ohgi-restaurant-deploy-phase-2`에 있으며 이 저장소에는 포함되지 않음) 먼저 진행한다. 해당 자료는 Spring과 AI 서버를 태스크 하나에 넣고, 로그를 `/ecs/PREFIX` 그룹으로 보낸다.

### EC2에 Docker Compose로 배포했다면

ECS를 새로 만들 필요가 없다. 11절의 EC2 경로로 로그와 메모리를 수집한 다음, 나머지 공통 절차를 진행한다. ALB나 RDS가 없다면 해당 위젯은 생략하거나 애플리케이션 지표로 대체한다.

### 준비물

- 실제 요청이 성공하는 배포 주소와 테스트 계정
- AWS CLI v2와 현재 사용할 계정의 로그인 프로필
- 이메일 수신이 가능한 주소
- 배포 리전, 로그 그룹, ECS 클러스터·서비스 이름, ALB·대상 그룹, RDS 식별자
- CloudWatch, SNS를 구성할 권한과 Billing의 Budgets 접근 권한

공유 교육 계정에서는 본인 이름표가 붙은 자원만 다룬다. Billing 접근 권한이 없다면 교육 담당자에게 프로젝트 예산을 설정해 달라고 요청한다. 콘솔에서 안 보인다고 배포용 역할에 관리자 권한을 추가하지 않는다.

PowerShell을 열어 예시 값을 내 것으로 바꾼다. 아래 로그 그룹은 이후 예제 전체에서 사용한다. 수업 배포의 `/ecs/내이름표`가 있다면 그 이름을 사용하고 중복 그룹을 만들지 않는다.

```powershell
$Region = 'ap-northeast-2'
$Profile = 'default'
$LogGroup = '/ecs/my-project'
$DashboardName = 'my-project-ops'
$TopicName = 'my-project-alerts'

aws --version
aws sts get-caller-identity --profile $Profile
```

출력된 계정 ID가 실습 계정인지 확인한다. SSO 프로필이라면 먼저 `aws sso login --profile 프로필이름`으로 로그인한다. 명령 예제는 같은 PowerShell 세션에서 이어서 실행한다.

## 3 먼저 30달러 예산과 비용 알림 만들기

30달러가 **AWS 크레딧인지, 사용 후 돌려받는 지원금인지**, 지원 기간 전체 금액인지 월별 금액인지 확인한다. 크레딧이라면 Billing의 Credits에서 잔액, 만료일, 적용 서비스를 확인한다. 월별 예산은 다음 달에 다시 시작하므로 지원금 전체 잔액을 대신하지 않는다.

1. AWS 콘솔에서 **Billing and Cost Management → Budgets → Create budget**으로 이동한다.
2. 세부 설정이 가능한 비용 예산인 **Cost budget**을 선택한다.
3. 이름은 `my-project-monthly`, 기간은 Monthly, 금액은 고정 USD 30으로 설정한다. 여러 달에 걸친 총 30달러 지원이면 지원 기간에 맞는 예산도 별도로 구성한다.
4. 개인 전용 계정이면 전체 서비스를 포함한다. 공유 계정이면 담당자와 프로젝트별 비용 구분 방법을 정한다. 태그 필터는 비용 할당 태그 활성화와 실제 태깅이 되어 있어야 쓸 수 있다.
5. 알림을 Actual 50%, Actual 80%, Actual 100%, Forecasted 100%로 추가하고 이메일 주소를 넣는다. 각각 실제 비용 15달러, 24달러, 30달러와 월말 예상 초과에 대응한다.
6. 예산을 만들고 알림 기준과 수신 주소가 저장됐는지 다시 확인한다. Budgets 이메일은 직접 지정할 수 있으므로 아래 장애 알림용 SNS를 기다리지 않아도 된다.

크레딧 차감 후 비용만 보면 실제 사용 규모가 가려질 수 있다. 크레딧으로 얼마나 사용했는지 추적하려면 고급 옵션에서 **크레딧을 제외한 사용 비용**을 기준으로 삼고, 크레딧 잔액도 따로 확인한다. [비용 예산 생성과 고급 옵션](https://docs.aws.amazon.com/cost-management/latest/userguide/create-cost-budget.html)

**예산 알림은 자동 결제 차단 장치가 아니다.** 비용 데이터가 갱신된 뒤 판단하므로 실시간으로 오지 않으며, 알림만 설정하면 서버가 자동으로 꺼지지 않는다. [Budgets 동작과 갱신 주기](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html)

### 예산을 지키는 실습 범위

- 대시보드 1개, 사용자 정의 지표 2개부터 시작한다.
- 로그 보존은 7일로 시작하고 전체 요청 본문과 DEBUG 로그를 계속 남기지 않는다.
- 서비스 CPU·메모리 확인을 위해 Container Insights를 먼저 켤 필요는 없다.
- 로그 검색은 최근 15분이나 1시간으로 제한하고, 로그 위젯이 있는 보드를 짧은 주기로 계속 새로고침하지 않는다.
- ALB, RDS, Fargate, NAT Gateway, 공인 IPv4, 로그 저장과 검색 등의 비용을 함께 계산한다. 외부 LLM API 비용은 AWS 예산과 별개일 수 있다.

무료 제공량과 크레딧 적용은 계정 조건에 따라 달라진다. 실행 전 서울 리전과 실습 시간을 넣어 [AWS Pricing Calculator](https://calculator.aws/)에서 배포 비용을 계산하고, [CloudWatch 요금](https://aws.amazon.com/cloudwatch/pricing/)도 확인한다. 이 구성 전체가 월 30달러 안에 들어간다고 가정하지 않는다.

## 4 CloudWatch Logs로 두 서버 로그 모으기

### 로그 그룹과 보존 기간

1. AWS 콘솔의 리전을 배포 리전으로 맞춘다.
2. **CloudWatch → Logs → Log groups**에서 배포 로그 그룹을 찾는다.
3. 없으면 위에서 정한 이름으로 생성한다. 지표 필터를 쓰려면 로그 클래스는 **Standard**를 선택한다.
4. 로그 보존 기간을 7일로 설정한다.

기존 그룹의 보존 기간은 CLI로도 지정할 수 있다.

```powershell
aws logs put-retention-policy --log-group-name $LogGroup --retention-in-days 7 --region $Region --profile $Profile
```

### ECS 태스크의 로그 설정

**ECS → Task definitions → 해당 정의 → Create new revision**으로 들어가 두 컨테이너의 Logging 설정을 확인한다. 아래는 컨테이너 정의 안에 들어가는 JSON 일부이며, 전체 태스크 정의를 대체하는 파일이 아니다.

Spring 컨테이너 예시:

```json
{
  "logConfiguration": {
    "logDriver": "awslogs",
    "options": {
      "awslogs-group": "/ecs/my-project",
      "awslogs-region": "ap-northeast-2",
      "awslogs-stream-prefix": "spring"
    }
  }
}
```

AI 컨테이너에도 같은 그룹과 리전을 넣고 `awslogs-stream-prefix`를 `ai`로 지정한다. 앱은 파일에만 쓰지 말고 **표준 출력과 표준 오류**로 로그를 보내야 한다.

Fargate의 **태스크 실행 역할 execution role**에 로그 스트림 생성과 기록 권한이 필요하다. 일반적으로 `AmazonECSTaskExecutionRolePolicy`에서 제공하는 `logs:CreateLogStream`, `logs:PutLogEvents`를 확인한다. 이 예시는 그룹을 미리 만들므로 실행 중 그룹 생성 권한은 요구하지 않는다. [ECS 로그 전송](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/using_awslogs.html)

새 리비전을 저장하고 **ECS → 클러스터 → 서비스 → Update service**에서 새 태스크 정의 리비전을 선택해 배포한다. 정의만 저장하면 기존 태스크에 적용되지 않는다. 새 태스크가 정상인지 확인한 뒤 브라우저에서 요청을 보내 로그 스트림에 새 기록이 쌓이는지 본다.

수업 Phase 2의 `aws/task-definition.yaml`에는 이미 `spring`과 `ai` 로그 설정이 있다. 그 설정을 유지했다면 보존 기간과 실제 수집 여부부터 확인하면 된다.

## 5 요청 ID 하나로 두 서버를 추적하기

### 애플리케이션에서 준비할 동작

CloudWatch가 요청 ID를 자동으로 만들어 두 서버에 붙여 주지는 않는다. 애플리케이션에서 다음 흐름을 구현하거나 기존 구현을 확인한다.

1. Spring이 요청을 받으면 UUID 같은 요청 ID를 생성한다. 외부 ID를 받아 쓰는 경우 길이와 문자 형식을 검증한다.
2. 요청 처리 로그에 `request_id`를 넣는다. Java MDC를 쓰면 요청 종료 시 정리하고 비동기 처리에도 전달한다.
3. Spring에서 AI 서버를 호출할 때 `X-Request-ID` 헤더로 같은 값을 보낸다.
4. AI 서버도 같은 ID로 로그를 남긴다. Python 비동기 서버에서는 요청별 context 변수를 사용해 다른 요청과 섞이지 않게 한다.
5. 응답 헤더에 ID를 넣어 브라우저 개발자 도구의 Network 탭에서 찾을 수 있게 한다. 프론트 코드가 헤더를 읽어야 한다면 CORS의 노출 헤더 설정도 필요하다.

아래처럼 **JSON 한 줄이 로그 이벤트 하나**가 되도록 출력하면 이후 지표 필터와 검색이 편하다. 기존 로그가 텍스트라면 ID 문자열 검색부터 하고, 6절의 JSON 필터는 로그 형식을 바꾼 뒤 적용한다.

```jsonl
{"service":"spring","event":"chat_request","request_id":"demo-req-001","level":"INFO"}
{"service":"ai","event":"chat_started","request_id":"demo-req-001","level":"INFO"}
{"service":"ai","event":"chat_completed","request_id":"demo-req-001","level":"INFO","duration_ms":2130}
{"service":"spring","event":"http_completed","request_id":"demo-req-001","level":"INFO","status":200,"duration_ms":2210}
```

이 이벤트 이름은 실습용 규약이다. 실제 서버가 다른 필드를 출력하면 아래 쿼리와 필터도 그 이름으로 바꾼다. JWT, API 키, 비밀번호, 사용자 상담 본문 등은 그대로 기록하지 않는다. 최근 채팅 위젯도 내용 대신 ID·성공 여부·시간을 보여주면 된다.

### CLI로 로그 보기

최근 10분의 두 서버 기록:

```powershell
aws logs tail $LogGroup --since 10m --format short --region $Region --profile $Profile
```

새 로그를 계속 보기. 종료는 Ctrl+C:

```powershell
aws logs tail $LogGroup --since 5m --follow --format short --region $Region --profile $Profile
```

ID 검색. 실제 응답에서 확인한 ID로 바꾼다:

```powershell
$RequestId = 'demo-req-001'
$IdPattern = '"' + $RequestId + '"'
aws logs tail $LogGroup --since 1h --filter-pattern $IdPattern --format short --region $Region --profile $Profile
```

두 서버가 서로 다른 로그 그룹이면 각 그룹에서 실행하거나 아래 Insights에서 두 그룹을 함께 선택한다. `tail`의 출력만으로 서버 간 인과관계가 확정되지는 않으므로 ID, 이벤트, 시간을 함께 읽는다. [CLI tail 사용법](https://docs.aws.amazon.com/cli/latest/reference/logs/tail.html)

### 콘솔에서 두 서버 로그 함께 검색

**CloudWatch → Logs Insights → Logs Insights QL**에서 두 서버의 로그 그룹을 선택한다. 시간 범위는 최근 15분으로 두고 실행한다.

```sql
fields @timestamp, service, event, request_id, level, duration_ms, @message, @logStream
| filter request_id = "demo-req-001"
| sort @timestamp asc
| limit 100
```

텍스트 로그라서 필드가 없다면:

```sql
fields @timestamp, @message, @logStream
| filter @message like /demo-req-001/
| sort @timestamp asc
| limit 100
```

**완료 기준:** 실제 채팅 요청 하나의 ID로 Spring 수신, AI 처리, 완료 또는 오류를 찾는다. AI 기록만 없다면 내부 호출 실패 또는 헤더 전달 누락을 조사한다. [Logs Insights 안내](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/AnalyzingLogData.html)

## 6 로그를 채팅 요청 수와 오류 수로 바꾸기

CloudWatch의 **Log groups → 해당 그룹 → Metric filters → Create metric filter**에서 아래 두 개를 만든다. 콘솔의 Test pattern에서 먼저 실제 로그 한 줄이 매칭되는지 확인한다.

| 설정 | 채팅 요청 | 오류 로그 |
| --- | --- | --- |
| 필터 이름 | ChatRequestsFilter | ErrorLogsFilter |
| 패턴 | `{ $.service = "spring" && $.event = "chat_request" }` | `{ $.level = "ERROR" }` |
| Metric namespace | MyProject/Operations | MyProject/Operations |
| Metric name | ChatRequests | ErrorLogs |
| Metric value | 1 | 1 |
| Default value | 0 | 0 |
| Unit | Count | Count |
| Dimensions | 지정하지 않음 | 지정하지 않음 |

채팅 시작 이벤트는 Spring에서 요청당 한 번만 남긴다. 양쪽 서버의 시작·완료 로그를 모두 세면 요청 한 번이 여러 번 집계된다. `ErrorLogs`는 **오류 로그 줄 수**이므로 실패 요청 수와 다르다. 동일 오류가 두 서버에서 기록되면 2가 될 수 있다.

필터는 만든 이후 들어온 로그부터 집계한다. 기존 로그가 있어도 새 요청을 보내야 한다. 기본값 0도 로그가 전혀 들어오지 않은 분까지 채워 주지는 않는다. 지표 필터는 Standard 클래스에서 지원된다. [지표 필터의 동작](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/MonitoringLogData.html)

사용자 ID나 요청 ID를 Dimensions에 넣지 않는다. 값이 계속 달라지면 사용자 정의 지표 수와 비용이 늘어난다. [필터 문법과 차원 주의사항](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/FilterAndPatternSyntaxForMetricFilters.html)

## 7 SNS 이메일 구독과 전달 테스트

1. 배포와 같은 리전에서 **Amazon SNS → Topics → Create topic**으로 이동한다.
2. 유형은 **Standard**, 이름은 `my-project-alerts`로 만든다.
3. 토픽에서 **Create subscription**을 누른다.
4. Protocol은 Email, Endpoint는 내 이메일 주소로 지정한다.
5. 받은 메일의 **Confirm subscription** 링크를 누른다.
6. SNS 구독 목록에서 `Pending confirmation`이 아닌 구독 ARN이 보이는지 확인한다.
7. 토픽의 **Publish message**로 제목 `AWS 관측성 테스트`, 본문 `SNS 이메일 전달 확인`을 보내고 수신을 확인한다.

확인 링크를 누르지 않으면 알림을 받을 수 없다. 이 단계는 SNS 자체 전달을 확인하는 것이며, 아직 경보가 작동한 것은 아니다. [SNS 이메일 구독](https://docs.aws.amazon.com/sns/latest/dg/sns-email-notifications.html)

## 8 CloudWatch 경보 만들기

### 먼저 오류 경보 하나 만들기

1. **CloudWatch → Alarms → All alarms → Create alarm → Select metric**으로 이동한다.
2. `MyProject/Operations`의 `ErrorLogs`를 선택한다. 안 보이면 필터 생성 후 새 오류 로그가 들어왔는지 확인한다.
3. Statistic은 **Sum**, Period는 **1 minute**로 지정한다.
4. Static threshold, **Greater than or equal to 1**을 선택한다.
5. Datapoints to alarm은 **1 out of 1**로 둔다.
6. Missing data treatment는 **Treat missing data as good 또는 not breaching**으로 선택한다.
7. Notification에서 **In alarm → 기존 SNS 토픽 my-project-alerts**를 연결한다. 복구 메일도 원하면 OK 상태 알림에 같은 토픽을 연결한다.
8. 이름은 `my-project-error-logs`로 저장한다.

오류가 드문 지표의 빈 구간을 정상으로 취급하는 설정이다. 서버가 완전히 죽어서 로그가 사라진 경우는 이 경보가 감지하지 못하므로 가용성 경보도 추가한다. [결측 데이터 처리](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/alarms-and-missing-data.html)

### 이후 추가할 경보

아래 숫자는 실습 시작값이다. 트래픽과 평소 응답 시간을 보고 조정한다.

| 대상 | 통계와 기간 | 예시 조건 | 결측 처리 |
| --- | --- | --- | --- |
| ECS CPUUtilization | Average 1분 | 80% 초과 3개 중 3개 | missing |
| ECS MemoryUtilization | Average 1분 | 80% 초과 3개 중 3개 | missing |
| ALB HTTPCode_Target_5XX_Count | Sum 1분 | 1 이상 1개 중 1개 | notBreaching |
| ALB HTTPCode_ELB_5XX_Count | Sum 1분 | 1 이상 1개 중 1개 | notBreaching |
| ALB HealthyHostCount | Minimum 1분 | 1 미만 2개 중 2개 | breaching |
| EC2 StatusCheckFailed 사용 시 | Maximum 1분 | 1 이상 2개 중 2개 | missing |

ALB 가용성 경보는 해당 LoadBalancer·TargetGroup 조합을 선택한다. 서비스가 있어야 하는 시간에 정상 대상이 0개인지를 본다. 계획적으로 서버를 내려 둔 실습 환경에서는 경보도 비활성화하거나 정리한다. ECS CPU 경보는 태스크 중단 자체를 대신 감지하지 않는다.

이메일은 보통 **상태가 ALARM으로 바뀔 때** 온다. 같은 ALARM이 계속 유지된다고 매분 반복 발송되는 것은 아니다. 임계값 평가와 전달에 시간이 걸리므로 오류 발생과 동시에 도착한다고 기대하지 않는다. [경보 상태 변경 알림](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Notify_Users_Alarm_Changes.html)

## 9 사진처럼 여섯 위젯 대시보드 만들기

**CloudWatch → Dashboards → Create dashboard**에서 `my-project-ops`를 만든다. 위젯을 아래 순서대로 추가한 뒤 2열 3행으로 배치하고 Save dashboard를 누른다. 시간 범위는 최근 1시간, 시간대는 Local 또는 Asia/Seoul에 맞춘다.

### 위젯 1 ECS CPU와 메모리

- Add widget → Line → Metrics를 선택한다.
- Namespace `AWS/ECS`에서 실제 `ClusterName`과 `ServiceName`이 일치하는 `CPUUtilization`, `MemoryUtilization`을 선택한다.
- Statistic은 Average, Period는 1분, Y축은 0~100%로 둔다.
- 제목은 `ECS 서비스 CPU와 메모리`로 저장한다.

서비스 지표는 태스크에 할당된 자원 대비 사용률이다. 로컬 PC의 메모리 사용률과 비교하지 않는다.

### 위젯 2 ALB 요청과 5XX

- Namespace는 `AWS/ApplicationELB`다.
- 실제 LoadBalancer 차원의 `RequestCount`, `HTTPCode_Target_5XX_Count`, 가능하면 `HTTPCode_ELB_5XX_Count`도 선택한다.
- Statistic은 **Sum**, Period는 **1분**으로 지정한다.
- 제목은 `분당 요청과 5XX`로 저장한다.

Target 5XX는 백엔드가 반환한 오류, ELB 5XX는 ALB가 생성한 오류다. 서로 구분해야 ALB 502 같은 문제를 놓치지 않는다. ALB 지표는 요청이 없을 때 빈 구간이 나타날 수 있고 헬스 체크 요청은 요청 지표에서 제외된다. [ALB 지표 정의](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-cloudwatch-metrics.html)

### 위젯 3 ALB 응답 시간

- 같은 namespace의 `TargetResponseTime`을 선택한다.
- 지표를 두 줄로 추가하고 통계를 각각 **p50**, **p95**로 설정한다. 직접 입력이 필요한 경우 percentile 값으로 입력한다.
- Period는 1분, 단위는 Seconds로 둔다. 요청이 적어 선이 끊기면 시간 범위를 늘리거나 Period를 5분으로 바꾼다.

p50은 가운데 수준, p95는 대부분의 요청이 그 시간 안에 들어온다는 뜻이다. 표본이 적으면 p95를 장기 성능 기준으로 해석하기 어렵다.

**SSE 채팅에서는 이 값이 전체 생성 완료 시간이 아니다.** ALB의 TargetResponseTime은 대상에 요청을 보낸 뒤 응답 헤더를 받기 시작할 때까지의 시간이다. 사용자가 체감하는 첫 토큰 시간과 전체 채팅 시간은 앱에서 별도로 측정한다. [TargetResponseTime 정의](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-cloudwatch-metrics.html)

### 위젯 4 RDS CPU와 연결 수

- Namespace `AWS/RDS`에서 해당 `DBInstanceIdentifier`의 `CPUUtilization`, `DatabaseConnections`를 선택한다.
- 둘 다 Average로 시작한다. 연결 수 피크를 찾을 때는 Maximum도 확인한다.
- CPU는 왼쪽 Y축 %, 연결 수는 오른쪽 Y축 Count로 둔다.
- 메모리가 필요하면 `FreeableMemory`를 추가한다. ECS 메모리 사용률과 단위가 다르다. [RDS 지표와 단위](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/rds-metrics.html)

### 위젯 5 채팅 요청과 오류 로그

- Namespace `MyProject/Operations`에서 `ChatRequests`, `ErrorLogs`를 선택한다.
- 둘 다 **Sum**, Period **1분**으로 지정한다.
- 제목은 `분당 채팅 요청과 오류 로그`로 저장한다.

### 위젯 6 최근 채팅 요청

Logs Insights에서 해당 로그 그룹을 선택하고 아래 쿼리를 실행한다. 결과를 확인한 뒤 **Add to dashboard**로 보드에 추가하고 Table 형식으로 표시한다.

```sql
fields @timestamp, service, request_id, event, level
| filter service = "spring" and event = "chat_request"
| sort @timestamp desc
| limit 20
```

JSON으로 바꾸기 전 텍스트 로그가 `[chat]`를 포함한다면 임시 쿼리를 쓸 수 있다. 메시지 원문에 개인정보가 없는지 먼저 확인한다.

```sql
fields @timestamp, @message
| filter @message like /\[chat\]/
| sort @timestamp desc
| limit 20
```

로그 위젯은 조회 범위와 새로고침에 따라 검색 비용이 발생한다. 실습 중 최근 1시간, 수동 새로고침부터 사용한다. [로그 검색](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/AnalyzingLogData.html), [CloudWatch 요금](https://aws.amazon.com/cloudwatch/pricing/)

## 10 실제 동작 검증과 장애 대응 연습

### 정상 요청 검증

1. 테스트 계정으로 챗봇에 요청을 3번 보낸다. 유료 LLM 호출이므로 대량 부하는 주지 않는다.
2. 브라우저 응답에서 요청 ID 하나를 기록한다.
3. CLI 또는 Insights에서 두 서버의 같은 ID를 찾는다.
4. 채팅 시작 로그가 요청당 한 번이면 해당 구간의 ChatRequests Sum이 3 증가하는지 확인한다.
5. 대시보드 요청 수와 CPU가 반응하는지 확인한다. ALB 요청 수에는 로그인과 다른 API도 포함되므로 채팅 수와 같을 필요는 없다.

### SNS 전달 검증

7절의 Publish message로 이메일을 받았는지 확인한다. 이 테스트와 다음 경보 테스트를 구분해서 기록한다.

### 오류부터 경보까지 전체 연결 검증

실습 환경에서만 사용할 내부 테스트 동작을 마련해 JSON 오류 로그 한 줄을 내보낸다. 인증된 테스트 기능이나 일회성 내부 작업으로 실행하고 종료 후 제거한다. 운영 DB 연결을 끊거나 공개 오류 API를 열 필요는 없다.

```json
{"service":"spring","event":"observability_test","request_id":"alarm-test-001","level":"ERROR","message":"intentional alarm test"}
```

1. 이 줄이 실제 컨테이너 표준 출력에 기록되게 한다. 로컬 파일에 저장하는 것만으로는 CloudWatch에 들어가지 않는다.
2. CloudWatch 로그에 나타났는지 확인한다.
3. ErrorLogs 지표가 1 증가하는지 확인한다.
4. `my-project-error-logs`가 ALARM으로 바뀌는지 확인한다.
5. SNS 이메일을 받고, 경보의 History에서 전송 내역을 확인한다.
6. 오류가 더 들어오지 않을 때 경보가 OK로 복구되는지 확인한다. 기존 데이터가 평가 범위에 남아 즉시 복구되지 않을 수 있다.

테스트 기능을 아직 만들 수 없다면 아래처럼 경보 상태만 임시로 바꿔 **경보에서 SNS까지 연결**을 검사할 수 있다. 실제 로그 수집·필터·임계값 계산 검증을 대신하지는 않는다.

```powershell
aws cloudwatch set-alarm-state --alarm-name 'my-project-error-logs' --state-value ALARM --state-reason 'manual notification test' --region $Region --profile $Profile
```

상태 전환 알림을 보려면 실행 직전 상태가 OK인지 확인한다. 설정된 경보가 다음에 지표를 평가하면 상태를 다시 판단한다. [SetAlarmState](https://docs.aws.amazon.com/cli/latest/reference/cloudwatch/set-alarm-state.html)

### 메일을 받았을 때의 대응 순서

1. 경보 이름, 발생 시각, 리전, 해당 자원을 확인한다.
2. 같은 시간대의 요청·5XX·CPU·메모리 그래프를 본다.
3. 오류 로그에서 요청 ID를 골라 두 서버의 흐름을 따라간다.
4. ECS 태스크의 Stopped reason과 최근 배포, ALB 대상 상태, DB 연결 상태를 확인한다.
5. 원인을 수정하거나 이전 정상 버전으로 되돌린다.
6. 정상 요청 성공, 오류 감소, OK 복구를 확인한다.

## 11 EC2와 Docker Compose를 쓰는 경우

ECS용 4절 대신 아래를 적용한다. 애플리케이션 로그 규약, 요청 ID, 필터, SNS, 경보는 공통이다.

### Docker 로그를 CloudWatch로 보내기

1. CloudWatch에 `/ec2/my-project` Standard 로그 그룹을 만들고 보존 기간을 7일로 둔다.
2. EC2에 연결할 IAM 역할을 만든다. 신뢰 대상은 EC2로 하고, 해당 로그 그룹의 스트림에 `logs:CreateLogStream`, `logs:PutLogEvents`를 허용한다. EC2 → 인스턴스 → Actions → Security → Modify IAM role에서 연결한다.
3. EC2에서 실행하는 Compose의 각 서비스에 다음 `logging` 부분을 합친다. 기존 image, ports, environment는 유지한다.

```yaml
services:
  spring-server:
    logging:
      driver: awslogs
      options:
        awslogs-region: ap-northeast-2
        awslogs-group: /ec2/my-project
        awslogs-stream: spring
  ai-server:
    logging:
      driver: awslogs
      options:
        awslogs-region: ap-northeast-2
        awslogs-group: /ec2/my-project
        awslogs-stream: ai
```

이 스트림 이름 예시는 EC2 한 대와 각 서버 한 개를 전제로 한다. 여러 인스턴스나 복제본이면 각각 고유 스트림 이름을 쓴다.

4. EC2의 Linux 터미널에서 `docker compose up -d --force-recreate spring-server ai-server`로 해당 컨테이너를 다시 만든다. 잠시 서비스가 끊길 수 있으므로 실습 시간에 적용한다.
5. CloudWatch에서 로그를 확인하고 PowerShell의 `$LogGroup`도 `/ec2/my-project`로 바꾼다.

AWS 인증은 **Docker 데몬**이 사용한다. 컨테이너 환경 변수에 키를 넣는 것으로 해결되지 않는다. EC2 인스턴스 역할을 사용하고 CloudWatch Logs API에 나갈 네트워크 경로도 확인한다. 로컬 Docker Desktop에서는 EC2 역할을 사용할 수 없으므로 이 설정을 그대로 적용하지 않는다. [Docker awslogs 드라이버](https://docs.docker.com/engine/logging/drivers/awslogs/)

### EC2 메모리 수집

EC2 기본 지표만으로는 메모리 사용률이 나오지 않는다. 아래는 **Amazon Linux 2023 EC2**에서 메모리 하나만 추가하는 예다. 다른 OS는 [공식 설치 안내](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/install-CloudWatch-Agent-on-EC2-Instance.html)의 패키지를 사용한다.

1. EC2 역할에 `CloudWatchAgentServerPolicy`를 연결한다.
2. EC2의 Bash 터미널에서 설치한다.

```bash
sudo dnf install -y amazon-cloudwatch-agent
```

3. 아래 내용을 `/tmp/cw-memory.json` 파일로 저장한다. 다음 예시는 메모리를 60초 주기로 보낸다.

```json
{
  "agent": { "metrics_collection_interval": 60 },
  "metrics": {
    "namespace": "CWAgent",
    "append_dimensions": { "InstanceId": "${aws:InstanceId}" },
    "metrics_collected": {
      "mem": { "measurement": ["mem_used_percent"] }
    }
  }
}
```

4. 같은 EC2의 Bash 터미널에서 적용한다.

```bash
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl \
  -a fetch-config -m ec2 -s -c file:/tmp/cw-memory.json
```

5. CloudWatch Metrics의 `CWAgent`에서 해당 InstanceId의 `mem_used_percent`를 찾는다. CPU는 `AWS/EC2`의 `CPUUtilization`을 사용한다. EC2 기본 CPU 지표는 5분 간격일 수 있으므로 처음에는 보드 Period도 5분으로 맞춘다.

이 메모리는 **EC2 호스트 전체**의 사용률이다. 개별 Docker 컨테이너의 메모리 사용률로 이름 붙이지 않는다. [에이전트 메모리 지표](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/metrics-collected-by-CloudWatch-agent.html)

### ALB와 RDS가 없다면

RDS 위젯은 생략한다. HTTP 요청이 끝날 때 `http_completed`, `status`, `duration_ms`를 JSON 로그로 남기고 아래 Insights 결과를 차트로 추가하면 요청 수, 5XX, 지연 시간을 볼 수 있다. HTTP 요청당 완료 로그 한 줄이 전제다.

```sql
filter service = "spring" and event = "http_completed"
| stats count(*) as requests by bin(1m)
```

```sql
filter service = "spring" and event = "http_completed" and status >= 500
| stats count(*) as server_errors by bin(1m)
```

```sql
filter service = "spring" and event = "http_completed"
| stats pct(duration_ms, 50) as p50_ms, pct(duration_ms, 95) as p95_ms by bin(1m)
```

마지막 쿼리는 앱이 기록한 밀리초 단위 처리 시간이다. ALB의 초 단위 응답 헤더 지연과 의미가 다르다. 경보까지 필요하면 5XX 로그에 대한 지표 필터를 별도로 만든다. Insights 보드만 추가하면 지표 필터 경보가 자동으로 생기지는 않는다.

## 12 자주 막히는 지점

| 증상 | 먼저 확인할 것 |
| --- | --- |
| 로그 그룹이 비어 있음 | 리전, 실행 역할, stdout 출력, 새 리비전 배포 여부, 외부 API 통신 경로 |
| Spring 로그만 검색됨 | AI 로그 그룹, 요청 ID 헤더 전파, AI 호출 성공 여부 |
| JSON 필드가 검색되지 않음 | 실제 로그가 한 줄 JSON인지, JSON 앞에 텍스트 접두사가 붙지 않았는지 |
| 채팅 요청이 2배로 집계됨 | 요청당 시작 로그 수, Spring과 AI 로그를 함께 세는 필터인지 |
| 지표 필터는 있는데 지표가 없음 | 필터 생성 후 새 매칭 로그가 발생했는지, 테스트 패턴과 필드 이름 |
| 그래프가 0 대신 비어 있음 | 요청·로그 자체가 없었는지, 기간 설정, 선택한 차원 |
| 메일이 안 옴 | SNS 구독 확정, 스팸함, 올바른 토픽 연결, 경보 Actions 활성화, History의 실패 이유 |
| 경보가 ALARM인데 새 메일이 없음 | 계속 같은 상태인지, OK에서 ALARM으로 실제 전환됐는지 |
| CPU는 보이는데 EC2 메모리는 없음 | CloudWatch Agent 설치·실행·권한과 CWAgent namespace |
| 보드의 채팅 시간은 짧은데 실제로는 느림 | ALB 응답 헤더 지연과 첫 토큰·전체 생성 시간을 혼동했는지 |
| 예산 알림이 늦음 | 비용 데이터 갱신 지연, 크레딧 포함 여부, 예산 범위와 실제 사용 계정 |

## 13 실습 종료 후 비용 정리

대시보드를 삭제해도 서버 비용은 계속 발생한다. 다음은 **본인의 실습 자원이며 더 이상 필요하지 않을 때만** 적용하는 목록이다. DB를 지우기 전 필요한 데이터와 백업부터 확보한다.

1. ECS 서비스를 계속 쓸지 결정한다. Desired count를 0으로 바꾸면 태스크 비용은 줄지만 ALB와 RDS 등은 남는다. 완전 종료라면 서비스와 관련 실습 자원도 정리한다.
2. 필요 없는 ALB와 리스너·대상 그룹을 정리한다.
3. RDS는 데이터와 최종 스냅샷 보관 여부를 확인한 뒤 정리한다. 스냅샷 저장 비용도 확인한다.
4. NAT Gateway, 사용하지 않는 VPC Endpoint, 공인 IP, EBS 볼륨과 스냅샷을 점검한다. EC2를 중지하는 것만으로 모든 비용이 없어지지는 않는다.
5. S3 파일과 ECR 이미지 중 필요 없는 것을 정리한다.
6. 불필요한 경보·대시보드·SNS 구독과 토픽을 삭제한다. 로그는 증빙이 필요한 범위만 보관하고 수집도 중단한다.
7. 비용 예산은 후속 비용을 확인할 동안 남겨 둔다. Billing에서 서비스·리전별 비용과 잔여 자원을 확인한다.

수업의 배포 자원을 사용했다면 기존 Phase 2 가이드 `HOWTO-PHASE-2.md`의 삭제 절차(로컬 수업 폴더에 있으며 이 저장소에는 포함되지 않음)도 함께 따른다. 공유 계정 전체를 대상으로 일괄 삭제하지 않는다.

## 14 완료 체크리스트와 발표 자료

- [ ] 30달러 지원 조건과 적용 기간을 확인했다.
- [ ] 비용 예산과 알림 수신 주소를 저장했다.
- [ ] 실제 요청이 배포 주소에서 성공한다.
- [ ] 두 서버의 로그가 CloudWatch에 들어온다.
- [ ] 요청 ID 하나로 두 서버의 처리 기록을 찾았다.
- [ ] 채팅 요청과 오류 로그 지표가 증가한다.
- [ ] SNS 테스트 이메일을 받았다.
- [ ] 실제 오류 로그로 경보와 이메일까지 연결되는지 검증했다.
- [ ] 정상 요청으로 복구를 확인했다.
- [ ] 대시보드의 지표 단위와 통계가 맞다.
- [ ] 실습 후 남길 자원과 정리할 자원을 확인했다.

발표에는 대시보드 화면, 동일 ID가 보이는 두 서버 로그, 경보 이메일, 간단한 장애 원인과 조치 기록을 남기면 된다. 계정 정보와 사용자 정보는 가린다.

처음 다시 시작할 때는 **3절 예산 → 4절 로그 → 5절 ID 추적 → 6~8절 오류 알림 → 9절 보드** 순서로 진행한다. 배포 방식이 EC2라면 로그 수집 단계만 11절로 바꾼다.
