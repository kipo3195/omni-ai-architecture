# 06. Message Audio Summary


## Implementation Stages

이번 변경은 **라벨 접수·Omni v2 실행 계약·D/S 혼합 실행·분할 결과의 개별 관리**에 적용한다.
아래 단계 구분은 목표 설계와 현재 구현 범위를 구분하기 위한 기준이며, 전체 서비스 통합 완료를 의미하지 않는다.

| 항목 | 이번 적용 범위 | 후속 범위 |
| --- | --- | --- |
| HTTP 경로 | 현재 구현 경로 유지 | 직접 요청 경로는 별도 확정 |
| Omni 계약 | contract_version=2, D/S/A, SCRIPT_READY·PART_READY·유형별 종료 결과 | 실제 Omni 구현 및 상호운용 검증 |
| Context | 현재 제목·본문·본문 형식(HTML/TEXT) 유지, 원본 수신자 목록으로 접근 검증 | 발신자·발송 시각·첨부 파일명 확장, Context fingerprint |
| 분할 결과 | execution별 uiParts, 음성 유형·생성 시도별 청크·논리 audioRef를 개별 영속화 | Ingress/Client 전달 및 재생 |
| 발신자 음성 | S/A 요청에 voice.type만 전달; profile_ref·profile_version 생략 | 프로필·동의 검증, S→D 대체 정책 |
| 캐시 | 기존 tenant·sourceRef·D/S·사양 버전 기준 유지, 청크 사양은 v2로 구분 | 원본·프로필·TTS 모델·언어·포맷별 식별 고도화 |
| Ingress 연동 | 이번 변경에서는 생성 결과 저장까지 | Omni 구현 완료 이후 결과 통지·전달 상태·Push 연동 |
| 음성 제공 | 제공 가능 상태와 청크 메타데이터 관리 | Omni 구현 완료 이후 조회·권한 검증·파일 릴레이·스트리밍 |

이후 User Outcome·전체 End-to-End Flow·전달 설계는 최종 목표를 설명한다.
후속 기능의 설계는 유지하되 이번 적용·검증이 끝난 기능으로 간주하지 않는다.

## User Outcome

쪽지 수신 시 매칭된 라벨 중 `audio_summary=Y`인 라벨이 있으면 음성 요약을 제공한다. 생성·Push 대상 선정은 auto_play와 무관하며, 자동 재생 여부는 Client가 판단한다. 사용자는 원문을 보기 어려운 상황에서도 발신자, 주요 업무, 회신·후속 조치와 마감 일정을 확인할 수 있다.

후속 고도화에서는 발신자의 유효한 음성 프로필과 사용 동의가 있으면 발신자 음색을 적용하고, 그렇지 않으면 기본 음성을 사용한다. 프로필·동의 검증과 대체 정책은 이번 구현에 포함하지 않는다.

생성 결과는 원본·음성 유형별로 연결해 저장하고 적격 수신자 간 공유한다. 향후 특정 쪽지나 채팅 메시지 한 건에 대한 직접 요청에서도 요청한 음성 유형의 기존 결과를 우선 재사용하고, 없으면 해당 유형만 추가 생성한다.

## Trigger and Label Configuration

Message owner가 라벨 필터와 실행 대상을 확정하고, AI Orchestrator는 전달받은 사실에 정책·권한 검증을 적용한다.

| Configuration | Description |
| --- | --- |
| Label Filter | 수신자 관점의 발신자·키워드 필터 조건 |
| `audio_summary` | `Y` / `N`. 음성 요약 사용 여부 |
| `auto_play` | `Y` / `N`. Client의 자동 재생 설정. 서버 생성·Push 대상 선정 조건에는 사용하지 않음 |
| `voice_type` | `D`(DEFAULT, 기본 음성) / `S`(SENDER, 발신자 음성) |

수신자별 필터를 평가하고, 매칭된 라벨 중 `audio_summary=Y`인 라벨이 있는 수신자를 생성·Push 적격 대상으로 선정한다. `voice_type`은 해당 적격 라벨에서 결정하며, 적격 수신자 목록에는 같은 사용자를 중복 포함하지 않는다. `auto_play=N`이어도 생성 후보와 Push 대상에 포함한다.

적격 수신자가 한 명 이상이면 쪽지 한 건에 대해 Orchestrator에 한 번 요청하고, 수신자 목록과 각 수신자의 음성 유형을 함께 전달한다. 모두 D이면 `D`, 모두 S이면 `S`, D와 S가 함께 있으면 `A`(ALL)로 요청한다. `A`는 두 음성 유형을 요청하는 계약 값이며 라벨에는 저장하지 않는다. 예를 들어 10명 모두 D이면 D 요청 1회와 수신자별 Push 10건으로 처리한다.

적격 수신자가 없으면 기존 쪽지 수신 처리만 수행한다. AI 처리 지연이나 장애는 쪽지 발송·수신에 영향을 주지 않는다.

## Trigger and Delivery Extension

| triggerType | 조건 | deliveryMode | routingRef |
| --- | --- | --- | --- |
| LABEL_MATCHED — 초기 지원 | 매칭된 라벨의 audio_summary=Y. auto_play와 무관 | RECIPIENT_PUSH | 생략 또는 null |
| USER_REQUESTED — 향후 확장 | 인증 사용자의 명시적 요청. 라벨 조건 불필요 | REQUEST_SESSION | 요청 session의 trusted reference 필수 |

`tenantId`는 실행의 tenant 경계다. 라벨 경로는 `recipients[]`의 사용자별로 정책·원본 접근 권한을 검증하고 전달 상태를 관리하며, 공유 생성을 특정 수신자 한 명의 실행으로 취급하지 않는다. 직접 요청의 `userId`는 인증된 요청 사용자이며 routingRef의 사용자와 일치해야 한다. Orchestrator는 허용된 진입 경로를 검증하고 deliveryMode를 확정한다.

요약 대상은 `sourceRef(type, ref)`로 표현한다. 초기에는 `MESSAGE`만 지원하며, 향후 `CHAT_MESSAGE`는 원본 owner의 Context·권한 조회 adapter와 AI 입출력 계약을 확장한다.

triggerType·라벨 정보·deliveryMode·routingRef는 Orchestrator가 관리한다. Omni AI Server에는 생성에 필요한 Context와 음성 옵션만 전달해 같은 요약·TTS 흐름을 재사용한다.

## End-to-End Flow

이번 Orchestrator 적용 흐름은 다음과 같다. 생성 실행 완료·실패 반영은 Ingress 전달과 독립적으로 처리한다.

```text
라벨 요청 접수 → 수신자별 정책·원본 접근 검증 → 필요한 D/S generation 확보
→ 접수 commit → 별도 Executor가 현재 Context 조회 및 immutable Omni 요청 영속화
→ 재사용·진행 중 유형 제외, 둘 다 신규이면 A 실행 1회 / 한 유형만 필요하면 D 또는 S 실행
→ SCRIPT_READY / PART_READY callback 또는 누적 status로 UI Part·청크·원본 매핑 개별 저장
→ 순번 연속성·유효기간에 따른 제공 가능 상태 갱신
→ 유형별 성공·실패·취소 및 최종 결과 목록 동기화
```

아래는 Ingress 통지·음성 제공까지 연결한 **후속 통합 목표 흐름**이다.

```text
쪽지 수신
→ Message owner: 수신자별 라벨 필터 및 audio_summary=Y 조건 평가
→ 적격 수신자·음성 유형 집계, 쪽지별 D/S/A 실행 후보 구성
→ 원본·수신 정보 저장 및 commit 완료 후 AI 호출 큐에 적재
→ Client Ingress의 AI 작업 스레드 → AI Orchestrator: 수신자 목록을 포함한 요청 1회
→ Orchestrator: 수신자별 정책·권한 검증, Context·필요 음성 사양 확정
→ 원본·음성 유형별 음성 요약 조회
   ├─ 유효한 결과: 재사용
   ├─ 동일 사양 생성 중: 기존 실행 결과 대기
   └─ 없음: 없는 유형만 Omni AI 비동기 실행 → LLM 요약·구어체·분할 → SpeechParts 영속화 → 단일 Worker TTS → 파일 저장
→ SCRIPT_READY / PART_READY callback 또는 status 조회로 순번별 UI 스크립트·유형별 청크·원본 매핑 저장
→ 적격 수신자별 UI 스크립트와 해당 음성 유형의 첫 재생 가능 청크 확인
→ 전달 대기 저장 → Orchestrator가 UI 스크립트·첫 청크 결과를 Ingress에 통지 → Ingress가 Push 발송
→ Client → Client Ingress → AI Orchestrator: 음성 조회·제공 권한 검증
→ Orchestrator → Client Ingress: 점진 전달 (HTTP/2 스트리밍 후보)
   ├─ 전체 생성 완료: 저장된 청크를 순서대로 전송 후 정상 종료
   └─ 생성 중: 준비된 청크 전송 → 연결 유지 → 후속 청크를 순서대로 전송
→ Client Ingress → Client: 기존 소켓으로 중계 → Client 재생
→ 최종 callback 또는 status 조회로 생성 종료·전체 결과 반영
```

청크 기반 점진 제공은 Omni 구현 완료 이후 아래 전달 설계를 따른다. 이번 결과 관리 단위는 전체 음성 파일이나 전체 스크립트 문자열이 아니라 개별 UI Part와 음성 청크다. 기존 전체 파일을 청크 결과로 추정 변환하지 않는다. 생성 종료 반영은 다운로드 연결의 유지·종료와 독립적으로 수행한다.

향후 사용자 직접 요청도 같은 조회·생성 흐름을 사용하며, 라벨과 무관하게 요청 시점의 사용자 음성 설정 또는 명시적으로 선택한 D/S 유형을 기준으로 처리한다. 라벨 경로에서 D만 생성했더라도 이후 S 직접 요청 시 S 결과가 없으면 그 시점에 S를 추가 생성한다. 결과는 Push 대신 요청 session의 현재 connection으로 전달하고 기존 Push 수신자에게 다시 알리지 않는다.

### Client Ingress Trigger Dispatch

초기 구현은 별도 후보 Map 대신 쪽지 처리 객체에 불변 AI 실행 후보를 연결해 기존 DB 작업 큐까지 전달한다. DB 저장 전에 요청하면 Orchestrator의 원본·수신 권한 조회가 저장보다 먼저 실행될 수 있으므로 다음 순서를 따른다.

- 공통 라벨 매칭 단계에서 audio_summary=Y인 수신자를 auto_play와 무관하게 생성·Push 후보에 포함한다. 쪽지별 요청 식별자와 적격 수신자 목록·수신자별 라벨 설정·음성 옵션 snapshot을 구성하고 D/S/A를 집계한다. DB 큐 등록 전에 구성을 완료하고 기존 Client 패킷·JSON에는 포함하지 않는다.
- 일반 TCP·WebSocket·예약 발송 모두 원본과 수신 정보가 저장되고, 트랜잭션 사용 시 commit까지 완료되어 Message Query Port에서 조회 가능한 시점에 AI 호출 큐로 전달한다. 예약 등록 시에는 요청하지 않는다.
- DB 완료 처리는 큐 적재까지만 수행하고, Orchestrator HTTP 호출은 별도 AI 작업 스레드에서 수행한다. 다중 DB 저장 시에는 조회 기준 저장소와 적재 주체를 정해 중복 적재를 제어한다.
- 별도 후보 Map의 TTL 정리 스케줄러는 두지 않는다. AI 큐 적재 실패·요청 만료를 구분해 기록하고 재시도 시 같은 식별자와 snapshot을 유지한다. 인메모리 전달은 재시작 복구를 보장하지 않으며, 보장이 필요하면 영속 전송 대기/outbox를 별도 설계한다.

## Responsibility

아래는 최종 목표 책임이다. Ingress 통지·전달 상태와 음성 조회·릴레이는 Omni 구현 완료 이후에 적용한다.

| Component | Responsibility |
| --- | --- |
| Message owner | 쪽지 저장·수신, 라벨별 실행 조건 확정, 적격 수신자·음성 유형 집계, 원본 Context·권한 제공 |
| Client Ingress | 사용자 인증, Client용 API·내부 호출 중계, trusted routingRef 구성, 수신자별 Push 발송·재시도·중복 방지, 음성 데이터 수신 및 Client 소켓 중계 |
| AI Orchestrator | 정책·권한, 실행·Ingress 결과 통지 Lifecycle, UI 스크립트·원본–음성·청크 매핑·캐시, 실행 요청, callback/status 복구, 제공 판단 및 Ingress 대상 스트림 릴레이 |
| Omni AI Server | durable 실행 접수, LLM 요약·구어체·분할, SpeechParts 영속화, 단일 TTS Worker, 개별 실행 복구, 파일 저장 및 결과 통지 |
| GPT-SoVITS V2 | 기본 참조 음성 또는 동의된 발신자 참조 음성 기반 합성 |
| Voice Profile Storage | 참조 음성·프로필 버전·동의 정보 관리 |
| Audio Storage / 파일 제공 계층 | 음성 파일·청크 저장·읽기·보존·삭제. Orchestrator가 내부 파일 제공 경로에서 읽어 Ingress로 릴레이 |
| Mobile Push Service | 음성 준비 알림 발송 |
| Mobile Client | 파일 수신, 최종 재생 판단 및 중복 재생 방지 |

Ingress는 생성 예약·실행·캐시 선택·파일 제공 권한을 판단하지 않는다. 해당 업무 판단은 Orchestrator가 소유한다.

## Contracts

이번 적용 계약은 `LABEL_MATCHED + MESSAGE`와 Omni v2 분할 결과다. HTTP 경로는 현재 구현을 유지한다.
USER_REQUESTED와 session 전달은 후속 구현 범위이며 라벨 전용 접수 endpoint에서는 지원하지 않는다.

| 호출 | 현재 유지 경로 |
| --- | --- |
| 라벨 접수 | POST `/api/v1/message-audio-summaries/label-triggered` |
| Omni 생성 | POST `/ai/v1/message-audio-summary/generate` |
| Omni 상태 조회 | GET `/ai/v1/message-audio-summary/executions/{executionId}` |
| Omni 결과 callback | POST `/api/v1/message-audio-summaries/execution-results` |

### Trigger Request

```text
POST /api/v1/message-audio-summaries/label-triggered

requestId
triggerId
tenantId
userId                             # USER_REQUESTED에서만 필수
triggerType: LABEL_MATCHED | USER_REQUESTED
sourceRef
  type: MESSAGE
  ref
recipients[]                       # LABEL_MATCHED에서 필수, 1명 이상
  userId
  voiceType: D | S
  matchedLabelIds[]
  eligibleLabelIds[]                # 1건 이상
occurredAt
expiresAt
audioOptions
  voiceType: D | S | A              # USER_REQUESTED는 D | S
routingRef                         # 직접 요청에서만 필수
  tenantId
  userId
  targetRef
    type: CLIENT_SESSION_CURRENT
    clientSessionId
  connectionType                   # 필요한 경우
```

위 필드 목록의 USER_REQUESTED 관련 항목은 향후 확장 계약이다. 현재 라벨 endpoint에서는 triggerType=LABEL_MATCHED만 허용하고 userId·routingRef는 생략 또는 null이어야 한다. `userId`·`recipients`·`routingRef`를 제외한 Trigger 필드는 공통 필수다. LABEL_MATCHED는 recipients가 필수이며 최상위 userId는 생략한다. 각 수신자의 eligibleLabelIds는 Message owner가 확정한 적격 라벨 목록으로, 비어 있지 않은 matchedLabelIds의 부분집합이다. 수신자별 voiceType은 해당 적격 라벨에서 결정하며, audioOptions.voiceType은 수신자별 유형을 집계한 D/S/A와 일치해야 한다. 이 경로의 routingRef는 생략 또는 null이다.

USER_REQUESTED는 인증된 userId와 routingRef가 필수이며 recipients와 라벨 목록을 요구하지 않는다. audioOptions.voiceType에는 요청 시점의 사용자 음성 설정 또는 명시적으로 선택한 D/S를 전달한다. routingRef의 하위 필드 중 connectionType만 선택 항목이며, 전달 대상을 특정 연결 종류로 제한할 때 사용한다.

식별 정보와 수신자 목록은 신뢰 가능한 Messenger 처리 결과와 인증 context에서 구성한다. routingRef가 있으면 최상위 tenantId·userId와 일치해야 하며, tenant가 다른 수신자·중복 사용자·잘못된 유형 조합은 거절한다. 접수 성공의 HTTP 202는 생성 완료를 의미하지 않는다.

### Message Context and Voice Profile

현재 Orchestrator는 기존 Message Query Port를 유지한다. 원본 수신자 목록으로 요청 수신자의 접근을 검증하고, Omni 생성 Context는 제목(subject)·본문(body)·본문 형식(body_format: HTML | TEXT)만 전달한다. 현재 owner adapter는 제목 msg_subject와 본문 msg_srh_contents를 사용하며 암호화된 본문으로 대체하지 않는다.

Context는 실행 준비 시 요청 JSON으로 고정해 저장하고, 동일 executionId의 복구·재전송에는 저장된 입력을 사용한다. 원본 버전·정규화 fingerprint에 따른 자동 무효화는 이번 범위가 아니다. 발신자 정보·발송 시각·첨부 파일명은 후속 Context 확장에서 추가하며, 첨부 파일 내부 분석은 제외한다.

음성 프로필·사용 동의는 후속 고도화에서 다룬다. 현재 D/S/A 요청은 voice.type만 전달하고 S/A에서도 profile_ref·profile_version을 보내지 않는다. 이 계약이 발신자 음성의 동의 검증 완료나 S→D 자동 대체를 의미하지는 않는다.

후속 프로필 계약에서는 tenant·사용자별 참조 음성, profileRef·version, 활성 상태와 사용 동의를 관리하고 합성 직전에 사용 가능 여부를 확인한다. 참조 음성과 화자 특징은 일반 Client에 제공하지 않는다.

### AI Task and Result

전체 파일 결과 계약과 호환되지 않으므로 생성 요청의 contract_version과 callback/status의 contractVersion은 **2**로 구분한다. 생성 요청은 snake_case, callback/status 결과는 camelCase를 사용한다.

```text
POST /ai/v1/message-audio-summary/generate
X-Tenant-Id: <tenantId>

execution_id
tenant_id
task_type: MESSAGE_AUDIO_SUMMARY
contract_version: 2
input
  request_id
  type: MESSAGE
  message
    message_ref                    # 원본 메시지 식별자, 필수
    subject                        # 선택
    body
    body_format: HTML | TEXT
  voice
    type: D | S | A                 # 재사용·진행 중 실행을 제외한 생성 필요 유형
  audio_options
    language: ko
    format: wav
```

`input.message.message_ref`는 원본 메시지 식별자(`sourceRef.ref`)이며 필수다. `input.message_ref`는 사용하지 않는다. Omni는 이 값을 callback/status의 `result.messageRef`로 동일하게 반환한다.

발신자 정보·첨부 파일명 등의 Context와 profile_ref·profile_version은 이번 요청에 포함하지 않는다.
초기 포맷은 wav이며 실제 Omni 출력·파일 제공 계층과의 호환성은 통합 시 검증한다.

Orchestrator는 D/S를 유형별로 조회하고 재사용하거나 진행 중 실행에 연결할 수 없는 유형만 요청한다.
둘 다 신규이면 D/S generation을 하나의 executionId에 연결하여 A로 한 번 실행한다.
A 요청에서 D가 이미 유효하거나 생성 중이면 S만 요청하며, 반대이면 D만 요청한다.
A는 별도 음성 결과나 캐시 유형이 아니며 수신자 목록은 Omni에 전달하지 않는다.
이전 input_type=SUMMARY와 전체 요약문 재전달 경로는 신규 실행에 사용하지 않는다.
별도 execution 간 SpeechParts 재사용은 Omni 구현·계약에서 후속 검증한다.

```text
ACCEPTED → RUNNING → SUCCEEDED | FAILED | CANCELLED

GET /ai/v1/message-audio-summary/executions/{executionId}
POST /api/v1/message-audio-summaries/execution-results

Callback
  eventId
  tenantId
  executionId
  taskType: MESSAGE_AUDIO_SUMMARY
  contractVersion: 2
  eventType: SCRIPT_READY | PART_READY | COMPLETED | FAILED | CANCELLED
  status
  result                           # SUCCEEDED에서 필수
  failureReason                    # FAILED에서 필수, 안전한 오류 정보
```

status 응답은 eventId·tenantId·eventType을 제외한 동일 실행 결과 envelope를 사용한다.
callback 접수 성공은 `{ "applied": true | false }`이며 중복·지연 결과는 덮어쓰지 않고 확인 응답한다. 잘못된 입력은 400, tenant 내 실행 부재는 404, 불변 결과 충돌·최종 결과 미동기화는 409, 저장소 장애는 503이다. 오류는 HTTP status와 body status가 일치하는 RFC 9457 `application/problem+json`으로 반환한다.
callback은 X-Tenant-Id와 body tenantId가 일치해야 한다. Orchestrator는 저장된 tenant·executionId·원본·요청 유형과 대조하고, callback 경로의 requestId 대신 자체 metadata로 원본과 요청을 복원한다.
비동기 실행 원칙은 [공통 Durable Execution 계약](../decisions/008-durable-asynchronous-ai-execution-and-result-reconciliation.md)을 따르며, 이 use case의 v2 분할 결과 형식은 아래와 같다.

#### UI Parts and Incremental Chunk Results

```text
result
  messageRef
  uiParts[]                        # 포함 시 0부터 연속된 전체 불변 UI 스크립트 snapshot
    chunkIndex
    uiText
  audio[]                          # 생성 요청에 포함된 D/S 유형별 결과
    requestedVoiceType: D | S
    voiceType: D | S
    audioRef                       # 유형·생성 시도별 논리 음성 ID, 개별 파일 ID가 아님
    status: RUNNING | SUCCEEDED | FAILED | CANCELLED
    chunks[]
      chunkIndex                   # 0부터 시작, 동일 생성 시도 내에서 고정
      chunkRef
      format
      durationMs
      sizeBytes
      expiresAt
    voiceProfileVersion            # 선택, 프로필 연동 후 활용
    failureReason                  # 해당 유형 FAILED에서 필수
```

| eventType | 실행 status | 결과 |
| --- | --- | --- |
| SCRIPT_READY | RUNNING | messageRef와 전체 uiParts |
| PART_READY | RUNNING | messageRef와 준비된 유형별 audio/chunks; 스크립트 중복 전송 불필요 |
| COMPLETED | SUCCEEDED | 전체 uiParts와 요청한 모든 유형의 SUCCEEDED·전체 청크 목록 |
| FAILED | FAILED | failureReason, 가능하면 유형별 누적 최종 결과 |
| CANCELLED | CANCELLED | 가능하면 유형별 누적 최종 결과 |

SCRIPT_READY는 Omni의 SpeechParts 영속화 직후, PART_READY는 TTS·개별 파일 저장·상태 반영 직후 전송한다.
PART_READY는 같은 result.audio[].chunks[] 구조로 증분 청크를 전달하며, status는 전체 uiParts와 생성된 청크·유형별 종료 상태를 누적 반환한다. Orchestrator는 두 경로를 동일한 멱등 반영 처리로 수렴시킨다.

uiParts는 tenant·executionId·chunkIndex로 개별 저장하며 첫 저장 이후 텍스트·순번·개수를 변경하지 않는다.
음성 청크는 tenant·생성 시도·chunkIndex로 개별 저장하고, audioRef와 생성 execution을 통해 UI Part와 연결한다.
전체 UI 스크립트 문자열이나 전체 음성 파일을 결과 관리 단위로 저장하지 않는다.
Omni 내부 ttsText는 callback/status에 포함하지 않으며 Orchestrator에도 저장하지 않는다.

Callback JSON 예시:

```json
{
  "eventId": "event-part-1",
  "tenantId": "ucware",
  "executionId": "execution-1",
  "taskType": "MESSAGE_AUDIO_SUMMARY",
  "contractVersion": 2,
  "eventType": "PART_READY",
  "status": "RUNNING",
  "result": {
    "messageRef": "message-1",
    "audio": [{
      "requestedVoiceType": "D",
      "voiceType": "D",
      "audioRef": "audio-d-1",
      "status": "RUNNING",
      "chunks": [{
        "chunkIndex": 0,
        "chunkRef": "file-d-0",
        "format": "wav",
        "durationMs": 1200,
        "sizeBytes": 48000,
        "expiresAt": "2099-01-01T00:00:00Z"
      }]
    }]
  }
}
```

같은 순번의 청크는 내용이 같으면 중복 반영하지 않고, 다르면 409로 거절한다.
SCRIPT_READY와 PART_READY 순서가 바뀌어도 각각 저장하고 나중에 제공 가능 상태를 다시 계산한다.
첫 재생 가능 상태는 대응 UI 텍스트와 0번부터 연속된 유효 청크가 확보된 경우다.
뒤 순번만 준비된 경우에는 저장하되 부분 제공 가능 상태로 판단하거나 순서를 건너뛰어 제공하지 않는다.

유형별 SUCCEEDED는 전체 UI 스크립트와 같은 순번·개수의 청크 저장·매핑을 전제로 한다.
최종 snapshot은 요청한 모든 유형의 종료 상태와 준비된 전체 청크 목록을 포함해야 한다.
불완전한 최종 결과는 반영을 롤백하고 실행을 RUNNING으로 유지해 status로 복구한다.
D/S 중 한 유형의 실패·취소가 다른 유형의 성공 결과를 무효화하지 않는다.
전체 FAILED/CANCELLED가 result 없이 오면 아직 RUNNING인 유형만 종료하며 이미 성공한 유형은 유지한다.
requestedVoiceType과 voiceType은 구분 저장하되, 이번에는 음성 대체 정책이 없으므로 서로 같은 유형만 수락한다.

callback은 즉시 전송하고 필요 시 제한적으로 재시도하되 Omni에 별도 callback Outbox·전송 상태 영속화·재전송 스케줄러는 두지 않는다.
Orchestrator는 결과를 복구에 필요한 기간 동안 보존하고 status로 누락을 복구한다.
Ingress 통지·첫 청크 Push·다운로드는 아래 후속 구현 범위다.

### Client Ingress Ready Notification Contract

음성 준비 통지의 lifecycle과 공개 event metadata는 AI Orchestrator가 소유한다.
Omni callback의 `eventId`, `eventType`, `status`는 생성 실행에 대한 정보이며 Client event metadata로 그대로 전달하지 않는다.
공개 event의 의미와 재전송 원칙은 [Client AI Feature Event Contract](../../components/messenger-client-ingress/client-ai-events.md)를 따른다.
아래는 Orchestrator → Ingress의 서버 간 계약이며, Client 공통 envelope로의 변환과 Push 전달은 Ingress 책임이다.
이 절은 계약 정의이며 각 서비스의 구현·배포 완료를 의미하지 않는다.

```http
POST /ai/deliveries/message-audio-summary/ready-notifications
Content-Type: application/json
Accept: application/json
X-Tenant-Id: TENANT001
```

```json
{
  "type": "MESSAGE_AUDIO_READY",
  "data": {
    "schema_version": 1,
    "tenant_id": "TENANT001",
    "user_id": "USER001",
    "delivery_id": "4c446fe3-79ec-47bf-996b-418cca3bd445",
    "lifecycle_id": "REQUEST001",
    "event_id": "a7f71f8e-6754-48b7-bcf9-c699ed6c9793",
    "revision": 1,
    "state": "AUDIO_READY",
    "occurred_at": "2026-12-11T05:44:12.061Z",
    "message_ref": "MSG001",
    "audio_ref": "AUDIO001",
    "sendID": "SENDER001",
    "sendName": "발신자",
    "expires_at": "2026-12-12T05:44:12.061Z"
  }
}
```

- `lifecycle_id`는 Ingress가 최초 요청에 부여하고 Orchestrator가 접수한 `request_id`다. 재시도·새 generation·공유 음성 재사용으로 바꾸지 않으며 execution ID나 message ref로 대체하지 않는다. 다른 request ID는 독립 lifecycle이다. JSON 키는 `lifecycle_id`이며 `lifecycleId`를 사용하지 않는다.
- `state=AUDIO_READY`는 해당 수신자의 음성 유형에 대해 UI 텍스트와 0번부터 연속된 유효 청크가 확보되어 재생을 시작할 수 있다는 공개 상태다. 전체 생성 성공·Ingress 접수·단말 수신·재생 완료를 뜻하지 않는다. 내부 RUNNING 또는 COMPLETED에서도 AUDIO_READY가 될 수 있다. Orchestrator DB의 내부 event 상태 READY는 전송 adapter에서 AUDIO_READY로 매핑한다. 이 endpoint의 공개 state는 AUDIO_READY만 정의하며 실패·취소 상태는 별도 계약 없이는 전송하지 않는다.
- `event_id`는 Orchestrator가 새 준비 event를 만들 때 발급·영속화하는 globally unique ID다. Omni callback ID와 구분하며 status 조회에 의한 복구와 캐시 재사용에서도 발급할 수 있어야 한다. 같은 lifecycle·음성 유형·generation의 준비 event를 여러 적격 수신자에게 전달할 때는 같은 event metadata를 사용하고 수신자별 `delivery_id`는 별도로 둔다.
- `revision`은 Client에 노출되는 단계의 순서다. UI 텍스트와 첫 재생 가능 음성이 모두 준비되어 처음 전달하는 `AUDIO_READY` 알림은 revision 1이다. D/S 준비 순서·generation·재생성·수신자별 fan-out·HTTP 재시도·후속 청크·전체 생성 완료로 증가시키지 않는다. 명시적 음성 요청에 대한 파일 제공 결과는 revision 2로 정의하며 재요청·재전송에도 2를 유지한다. 현재 Orchestrator에는 파일 제공 API와 revision 2 결과 처리가 구현되지 않았다. revision 전용 카운터 테이블은 사용하지 않는다.
- `occurred_at`은 준비 event를 최초 생성·영속화한 UTC RFC 3339 시각이다. Omni 생성 시각이나 HTTP 재시도 시각으로 대체하지 않는다. `expires_at`도 실제 청크 유효기간의 UTC RFC 3339 시각을 전송한다.
- 동일 전달의 retry·재시작 복구는 `delivery_id`, `lifecycle_id`, `event_id`, `revision`, `state`, `occurred_at`, 결과 참조와 만료 시각을 유지한다. 신규 event metadata와 수신자별 전달 대기는 같은 트랜잭션에서 저장하여 네트워크 재시도가 새 event를 만들지 않게 한다.
- 같은 준비 event 이후의 후속 청크·전체 생성 완료·Ingress 접수는 새 공개 event나 revision을 만들지 않는다. 캐시 재사용이라도 최초 request ID가 다르면 별도의 lifecycle event와 전달을 만든다.
- `sendID`, `sendName`은 접수 시 확보한 발신자 metadata이며 값이 없으면 생략한다. 기존 필드명을 유지하고 Client 공통 envelope 변환은 Ingress에서 수행한다.

Ingress 접수 성공은 HTTP 202와 아래 receipt로 확인한다. 이는 Push 발송·단말 수신 성공을 의미하지 않는다.

```json
{
  "delivery_id": "4c446fe3-79ec-47bf-996b-418cca3bd445",
  "status": "ACCEPTED"
}
```

Ingress는 필수 metadata 누락·잘못된 타입·지원하지 않는 state를 HTTP 400의 RFC 9457 `application/problem+json`으로 거절한다.
HTTP status와 Problem Details의 status를 일치시키고 내부 정보·인증 값은 노출하지 않는다.

### Push Payload — Omni 구현 완료 이후

아래는 후속 전달 계약이다. 이번 구현에는 Ingress 결과 통지·수신자별 전달 상태·Push 발송 연동을 포함하지 않는다.

```json
{
  "type": "MESSAGE_AUDIO_READY",
  "data": {
    "schema_version": 1,
    "delivery_id": "DELIVERY001",
    "lifecycle_id": "REQUEST001",
    "event_id": "a7f71f8e-6754-48b7-bcf9-c699ed6c9793",
    "revision": 1,
    "state": "AUDIO_READY",
    "occurred_at": "2026-12-11T05:44:12.061Z",
    "message_ref": "MSG001",
    "audio_ref": "AUDIO001",
    "expires_at": "2026-12-12T05:44:12.061Z"
  }
}
```

Push에서도 위 준비 event의 lifecycle_id·event_id·revision·state·occurred_at을 유지한다. 아래 예시는 기존 MESSAGE_AUDIO_READY payload이며 Client 공통 envelope 변환은 Ingress에서 수행한다.

Push에는 원문·요약·음성 파일을 포함하지 않는다. 수신자별 voiceType에 대응하는 audioRef를 전달하며, 같은 유형의 수신자는 같은 audioRef를 공유한다. 수신자별 stable deliveryId로 재전송과 중복 처리를 연결한다.

Push는 전체 생성 완료가 아니라 **UI용 스크립트와 해당 수신자 음성 유형의 첫 재생 가능 청크가 모두 준비된 시점**에 발송한다. Orchestrator는 UI 스크립트·첫 청크 메타데이터·deliveryId를 Ingress에 통지하고, Ingress가 Push를 발송한다. Orchestrator는 Ingress 통지 접수 상태만 관리하며 Push 발송 상태는 Ingress가 관리한다.
청크 저장과 원본·음성·청크 매핑을 반영하고 수신자별 전달 대기를 영속화한 뒤 전송한다.
D가 먼저 준비되면 D 대상에게 알리고, S 대상은 실제 제공할 S 또는 정책상 대체 D가 준비될 때 알린다.
유효한 기존 결과를 재사용하면 이미 재생 가능하므로 전달 대기 등록 후 알릴 수 있다.
동일 전달의 후속 청크와 전체 생성 완료는 새 MESSAGE_AUDIO_READY Push를 만들지 않으며, 재시도는 같은 deliveryId를 사용한다.
audio_ref는 첫 청크 파일이 아닌 논리 음성 결과의 식별자이고, 알림만으로 전체 생성 완료를 의미하지 않는다.
Client는 재생 시 조회·스트림의 현재 상태를 확인한다. Push 지연 중 만료·실패·권한 변경이 발생할 수 있다.

### Audio Download — Omni 구현 완료 이후

아래 GET 경로와 권한 검증·파일 릴레이·청크 스트리밍은 후속 설계이며 현재 구현된 endpoint가 아니다.

```text
Client → Client Ingress → AI Orchestrator
GET /api/v1/message-audio-summaries/audio/{audioRef}
```

Client용 API는 Ingress가 인증 후 중계한다. Orchestrator는 audioRef의 원본 매핑, 현재 사용자의 원본 접근 권한, 음성 정책과 파일 유효기간을 검증한다. tenantId·userId는 Ingress의 검증된 인증 context를 사용한다.

다운로드에는 요청 당시 routingRef나 Push 수신 이력이 필요하지 않다. 직접 요청에서 재사용한 audioRef도 같은 API를 사용한다. 파일 부재·만료 시 생성은 별도 요청으로 처리한다.

다운로드 응답은 전달 방식과 무관하게 전체 uiParts와 각 독립 음성 파일의 chunkIndex를 제공한다. 생성 완료 후 다시 듣기에서도 저장된 전체 uiParts와 모든 파일을 순서대로 제공한다. Client는 현재 실제 재생 중인 파일의 chunkIndex에 해당하는 uiText를 강조하며, 수신 순번이나 다운로드 진행률로 재생 위치를 판단하지 않는다. 재접속 시에도 전체 uiParts를 조회할 수 있다.

#### Chunked Audio Delivery

청크 기반 점진 제공에서는 개별 REST + 결과 통지와 HTTP/2 응답 스트리밍을 비교한다. 둘 다 최초 재생 지연 단축을 충족하며, 요청 횟수·동시 연결·복구 비용을 측정한 뒤 선택한다. 아래 스트리밍 세부 사항은 HTTP/2 선택 시 적용한다.
Orchestrator는 파일 제공 계층에서 준비된 청크를 읽어 릴레이하고, Ingress는 기존 Client 소켓으로 중계한다.
HTTP/2 적용은 이 구간의 전송 선택이며, Client 소켓이나 저장소 연결까지 같은 프로토콜을 요구하지 않는다.
Orchestrator는 생성·변환을 수행하지 않으며 파일 저장·보존 책임은 기존 파일 제공 계층에 둔다.

```text
인증된 음성 요청(audioRef, 재개 위치)
→ Orchestrator: 현재 정책·원본 접근 권한·청크 유효성 검증
→ 전체 uiParts 제공 및 준비된 청크를 순번대로 전송
   ├─ 전체 생성 완료: 남은 청크 전송 → 정상 종료 신호
   └─ 생성 중: 새 청크 준비를 기다림 → 다음 청크 전송 반복
→ 생성 실패·취소: 실패 종료 신호
```

전체 생성 완료와 생성 중 모두 같은 스트리밍 경로를 사용하며 완료 파일 전체를 메모리에 모으지 않는다.
RUNNING만을 이유로 다운로드를 거절하지 않는다. 아직 재생 가능한 청크가 없으면 NOT_READY와 재조회 지침을 응답하며,
미준비 요청의 무기한 연결 대기는 기본 동작으로 두지 않는다.
조회 metadata는 executionStatus, availability, generationFinished, availableThroughChunkIndex,
최종 결과 동기화 여부를 구분해 제공한다. 파일·청크 식별자만으로 접근 권한을 인정하지 않는다.

HTTP/2 DATA 프레임 경계는 음성 청크 경계가 아니다. 청크 순번·길이·포맷 초기 정보·정상 종료·오류 종료를
표현하는 애플리케이션 framing을 정하고, Ingress와 Client가 해석할 수 있도록 한다.
독립 음성 파일의 단순 연결을 연속 재생 가능한 형식으로 가정하지 않는다. 구체 media type과 framing은 구현 전 확정한다.
응답 시작 후 실패는 이미 전송한 HTTP 상태를 바꾸지 않고 스트림 오류 종료로 전달한다.

새 청크 감지는 HTTP/2와 별개다. Omni AI callback을 우선 사용하고, 누락은 공용 status 폴링으로 복구한다.
callback을 제공하지 못하는 환경에서는 공용 폴링으로 감지한다. 브로커를 필수 의존성으로 두지 않는다.
연결마다 파일·DB 감시 전용 스레드를 만들지 않고 실행 단위로 새 청크를 확인해 활성 구독에 전달한다.
Ingress는 HTTP 응답 도착 시 Client 소켓으로 전달하며 별도로 생성 상태를 반복 감시하지 않는다.
다중 Orchestrator 인스턴스의 활성 구독 동기화는 확장 시 별도 검증한다. 스트리밍 세션은 영속화하지 않는다.

클라이언트 연결별 마지막 처리 청크 순번을 사용해 재접속 시 다음 순번부터 재개하고, 동일 청크 중복을 제거한다.
청크 내부에서 연결이 끊기면 해당 청크부터 재요청하므로 완전한 청크 수신을 기준으로 재개 위치를 확정한다.
느린 수신자에 대한 버퍼 상한과 역압을 적용하고, 상한 초과 시 연결을 종료하고 재개하도록 한다.
Ingress·Orchestrator·중간 프록시의 버퍼링, 유휴 타임아웃과 전체 요청 제한 시간을 함께 정한다.
연결 종료는 공유 생성의 취소를 뜻하지 않는다. 이후 다운로드는 재인증·권한 검증 후 이어갈 수 있다.

## Audio Mapping and Cache

현재는 sourceRef·유형별 generation·execution·논리 audioRef·개별 청크를 연결해 영속 관리한다. 같은 A execution의 D/S generation은 동일 UI Part 목록을 공유한다. 목표 논리 모델은 `sourceRef ↔ assetId ↔ audioRef`이며 현재 유형별 생성 시도 연결로 결과를 구분한다.

이번 캐시 식별 기준은 기존 `tenantId + sourceRef + voiceType(D/S) + specificationVersion`을 유지한다.
전체 파일 v1을 분할 결과로 오인하지 않도록 음성 사양 버전은 v2로 구분한다.
유효한 전체 결과 재사용에는 AVAILABLE·COMPLETED·STORED·논리 audioRef·생성 종료·최종 결과 동기화 완료·유효기간을 확인한다.
A는 D/S의 집계이며 별도 캐시 키가 아니다. 실패·만료 유형만 새 generation 시도로 생성하고 기존 정상 유형은 유지한다.
원본 변경 자동 무효화와 프로필·모델·언어·포맷별 캐시 식별은 이번에 고도화하지 않는다.

아래 Context fingerprint·세부 생성 사양·동의 철회 정책과 직접 요청 재사용은 **후속 고도화 목표**다.

신규 생성과 기존 결과 제공 모두 사용자별로 `Global → Feature → User` 순으로 AI 정책을 평가하고 현재 원본 접근 권한을 확인한다. 라벨 경로에서는 검증을 통과한 수신자의 필요 유형만 생성하고 해당 수신자에게만 전달한다. 검증 후 남은 수신자 기준으로 필요 음성 유형을 재집계하며, A 요청에서 S 수신자가 모두 제외되면 D로 축소한다.

후속 고도화의 재사용 기준은 다음과 같다.

```text
tenantId + sourceRef + 원본 Context 버전/fingerprint + 생성 사양
```

생성 사양에는 요약 규칙·계약 버전, 음성 유형(D/S)·프로필 버전, TTS 모델·언어·포맷을 반영한다. A는 요청 집계 값이며 별도 음성 유형이나 캐시 키가 아니다. userId·triggerType과 요청·전달 식별자는 제외하므로 같은 Context·생성 사양의 결과를 수신자 간 및 직접 요청에서도 재사용할 수 있다. 사용자별 Context나 생성 사양이 다르면 공유하지 않는다.

- 유효한 READY 전체 결과는 LLM·TTS 호출 없이 제공한다. 생성 중인 결과의 준비된 청크 제공은 전체 결과 캐시 적중과 구분한다.
- 동일 사양이 생성 중이면 기존 실행에 합류하며, 생성 시작은 원자적으로 제어한다. 합류한 요청도 권한 검증 후 준비된 청크부터 제공받을 수 있다.
- 원본 변경·파일 만료·권한 또는 음성 동의 철회가 있으면 재사용을 제한한다.
- S 실패로 정책상 대체 생성한 D 음성은 실제 사양으로 기록하며 S 결과로 재사용하지 않는다.

라벨 경로에서 D만 생성한 뒤 사용자가 S로 직접 요청하면 D의 존재만으로 요청을 완료하지 않는다. 유효한 S가 있으면 재사용하고, S가 생성 중이면 해당 실행을 기다리며, 없으면 현재 정책·권한·발신자 동의를 검증한 뒤 S를 추가 생성한다. 기존 D는 유지하고 재생성하지 않으며, 동일 생성 사양의 기존 SpeechParts는 재사용할 수 있다. 재사용 시 UI 텍스트와 음성 파일의 순번 매핑을 유지한다. S를 먼저 생성한 뒤 D를 요청하는 경우도 같은 유형별 조회 규칙을 적용한다. 설정 변경만으로는 생성하지 않으며 실제 직접 요청 시 평가한다.

재사용은 동일 tenant 내에서만 허용한다. 여러 requestId·수신자가 진행 중인 하나의 executionId를 공유하고, 완료 후 같은 유형의 assetId·audioRef를 참조할 수 있다. 한 요청이 D/S별로 서로 다른 기존·신규 executionId와 연결될 수도 있다.

요청 Lifecycle과 수신자별 전달 상태·deliveryId는 별도로 관리한다. 캐시 적중 시 새 Omni 실행을 만들지 않으며, 기존 asset과 그 원본 생성 executionId를 추적한다. 한 수신자의 전달 실패는 공유 음성 결과와 다른 수신자의 전달 상태를 변경하지 않는다.

## AI Workflow

```text
쪽지 Context 정규화
→ 단일 LLM 호출: 요약·구어체 변환·SpeechParts 분할 및 검증
→ SpeechParts(chunkIndex, uiText, ttsText) 영속화 → SCRIPT_READY
→ 유형별 작업 enqueue → 단일 Worker가 순서대로 GPT-SoVITS V2 합성
→ 개별 파일 저장·상태 반영 → PART_READY
→ 전체 성공 또는 최종 실패 영속화 → 종료 callback
```

음성 요약의 품질은 발음·음색뿐 아니라 전달 내용의 정확성과 완결성도 포함한다. 현재 LLM 입력은 기존 제목·본문·본문 형식이며 별도 발신자·첨부 정보는 전달하지 않는다. 후속 Context 확장에서는 발신자 정보 등을 추가하여 누가 무엇을 전달하고 어떤 조치를 요청하는지 이해할 수 있는 낭독문을 생성한다. TTS 수행 전에는 주요 내용의 누락·왜곡과 원문에 없는 정보의 생성 여부를 검증한다.

요약은 현재 제목·본문에 명시된 주요 업무·회신·후속 조치·마감을 중심으로 생성하고, 발신자나 첨부 정보를 추정하지 않는다. 발신자·첨부 파일명은 후속 Context 확장에서 반영하며 첨부 파일 내부 분석은 이번 범위에 포함하지 않는다. 분할 목표는 ttsText 기준 초기 약 100자로 설정하되 문장·의미 경계를 우선한다. 최적 길이는 최초 Push·재생 지연, 전체 생성 시간, 품질 및 재생 중단 측정으로 결정한다.

초기 합성 엔진은 GPT-SoVITS V2 CPU를 사용한다. 기본 음성과 발신자 음성은 각각의 참조 음성 프로필로 합성하며 발음·음색 유사도·생성 지연을 검증한다. 사용자별 모델 학습은 포함하지 않는다. 생성 음성임을 Client에서 안내할 수 있어야 한다.

쪽지 원본은 LLM 입력이며, 단일 LLM 호출에서 의미와 분할 경계가 일치하는 `uiText`(표시용)와 `ttsText`(합성용)를 쌍으로 생성한다. 예를 들어 UI의 `API`는 TTS에서 `에이피아이`로 표현할 수 있다. 각 Part의 순번과 텍스트는 영속화 이후 변경하지 않으며, 동일 실행의 D/S 유형은 같은 SpeechParts를 공유한다. 전체 UI 스크립트는 uiParts를 순서대로 결합하여 구성하고 별도 저장하지 않는다.

Omni 내부 LLM 생성·영속화 데이터 예시:

```json
{
  "speechParts": [
    {
      "chunkIndex": 0,
      "uiText": "API 테스트를 오후 3시까지 완료해 주세요.",
      "ttsText": "에이피아이 테스트를 오후 세 시까지 완료해 주세요."
    },
    {
      "chunkIndex": 1,
      "uiText": "테스트 결과를 회신해 주세요.",
      "ttsText": "테스트 결과를 회신해 주세요."
    }
  ]
}
```

Orchestrator에 전달하는 SCRIPT_READY의 result는 다음과 같다. speechParts 전체와 ttsText는 전달하지 않는다.

```json
{
  "messageRef": "message-1",
  "uiParts": [
    { "chunkIndex": 0, "uiText": "API 테스트를 오후 3시까지 완료해 주세요." },
    { "chunkIndex": 1, "uiText": "테스트 결과를 회신해 주세요." }
  ]
}
```

### Omni AI Execution and Recovery

전체 실행은 공통 Durable Execution 계약의 ACCEPTED/RUNNING/SUCCEEDED/FAILED/CANCELLED를 유지한다. LLM 결과 영속화 여부로 준비 단계와 TTS 단계를 구분한다. 개별 작업은 `(tenantId, executionId, audioRef, chunkIndex)`로 식별하며 SpeechParts, PENDING/RUNNING/COMPLETED/FAILED, retryCount, nextRetryAt, 실행 소유권 정보를 영속화한다. 개별 실행 상태와 ttsText는 Omni AI 내부 정보다. 전체 분할 개수는 uiParts 목록에서 도출하며 별도 사전 통지하지 않는다.

DB를 실행 상태의 원본으로 사용하고 In-memory Queue에는 실행 식별자만 등록한다. 최초 등록과 복구 스케줄러는 공통 enqueue를 사용하며, In-memory Set에 원자적으로 추가된 식별자만 Queue에 등록한다. 등록 실패 시 Set에서 제거하고 Worker는 DB 상태를 조건부 변경한 뒤 실행한다. 실행 결과 영속화 이후 Set에서 제거하며, DB 반영 실패 시에도 등록이 영구 고착되지 않도록 소유권 만료 및 재조정 경로를 둔다.

복구 스케줄러는 재시도 시각이 도래한 PENDING 또는 소유권이 만료된 RUNNING을 조회한다. Set에 있는 정상 대기·실행 작업은 중복 등록하지 않는다. 재시작 시 DB에서 Queue와 Set을 재구성한다. 동일 음성 유형의 앞 순번이 완료되기 전에는 뒤 순번을 실행하지 않는다. 최종 실패한 음성 유형의 후속 작업은 실행하지 않는다. 단일 Omni AI 프로세스·단일 Worker를 초기 전제로 하며 별도 영속 Queue나 Broker는 도입하지 않는다.

파일 저장과 DB 갱신은 원자적이지 않으므로 결정적 파일 식별자와 저장 완료 검증으로 불일치를 복구한다. LLM 결과 저장 이후 재시작 시 LLM을 반복 호출하지 않는다.

## State and Idempotency

다음 상태도는 Omni 구현 완료 이후 적용할 요청·전달 Lifecycle 목표이며 생성 실행과 파일·청크 상태를 대신하지 않는다. 현재 요청 Lifecycle은 DETECTED를 유지하며 생성·청크·제공 가능 상태를 별도로 관리한다.
DELIVERY_PENDING 진입은 UI 스크립트와 필요한 유형의 첫 재생 가능 청크 확보를 기준으로 하며, 전달 완료 후에도 공유 생성은 진행 중일 수 있다.

```text
DETECTED → PROCESSING → DELIVERY_PENDING → COMPLETED
종료·실패: BLOCKED_BY_POLICY | EXPIRED | FAILED | CANCELLED | DELIVERY_FAILED
캐시 적중: DETECTED → DELIVERY_PENDING
```

### Generation and Availability State

이번에는 전체 execution 상태와 유형별 종료·청크 상태를 개별 관리한다.
현재 generation 저장소는 QUEUED/RUNNING/COMPLETED/FAILED를 유지하고 실패·취소를 FAILED로 집계한다.
정확한 유형별 SUCCEEDED/FAILED/CANCELLED는 execution–generation 연결에 보존하며 전체 execution에서도 CANCELLED를 구분한다.
아래 생성 상태의 CANCELLED는 논리 종료 상태이고 기존 generation의 물리 status 컬럼과 구분한다.

| 구분 | 상태·정보 | 의미 |
| --- | --- | --- |
| 생성 실행 | QUEUED / RUNNING / COMPLETED / FAILED / CANCELLED | 전체 생성의 진행·종료. Omni의 SUCCEEDED를 내부 COMPLETED로 매핑 |
| 제공 가능 여부 | NOT_READY / PARTIALLY_AVAILABLE / AVAILABLE / UNAVAILABLE | 처음부터 연속된 재생 가능 청크 또는 전체 결과의 제공 가능 여부 |
| 개별 청크 (Orchestrator) | 저장 완료된 결과만 관리 | 순번·파일 참조·크기·유효기간. 미생성 작업 상태는 Omni AI 소유 |
| 생성 종료 | generationFinished | 성공·실패·취소 등으로 더 이상 새 청크가 생성되지 않는지 |
| 최종 결과 동기화 | resultSynchronized | 성공한 유형의 최종 청크 목록과 UI Part 매핑 반영 완료 여부 |

제공 가능 여부는 현재 저장·매핑된 연속 청크와 유효성을 기준으로 판단하고 사용자별 접근 권한은 별도로 검증한다.
RUNNING + PARTIALLY_AVAILABLE은 정상 상태다. 생성 성공·전체 청크 확보 시 AVAILABLE이며,
재생 가능한 청크가 없이 실패·만료·무효화되면 UNAVAILABLE이다.
최종 실패한 음성 유형은 저장된 청크가 남아도 UNAVAILABLE로 판단하고 신규 다운로드를 제한한다. 다른 정상 음성 유형에는 영향을 주지 않는다.
생성 종료 여부만으로 정상 종료를 판단하지 않고 성공 상태와 최종 결과 목록의 동기화 완료를 함께 확인한다.
현재 생성 단계의 진행률이나 다운로드 연결의 생존 여부로 생성 완료를 판정하지 않는다.

요청을 기존 실행에 연결했다는 WAITING 판정은 다운로드 금지가 아니다.
CREATED/WAITING/REUSED는 실행 확보의 처리 결과이며 DB 생성 실행 상태와 구분한다.
전체 결과 재사용 조건과 부분 청크 제공 조건을 분리하고, audioRef 아래의 청크 목록을 개별 관리한다.

- 요청 Lifecycle과 원본·asset·실행·전달 연결을 영속화한다.
- 라벨 자동 요청은 tenant·원본·feature·triggerType으로 중복을 방지한다. 생성은 원본·Context·유형별 생성 사양을 기준으로 중복을 방지한다.
- 직접 요청의 재전송은 requestId로 멱등 처리한다. 새 requestId도 기존 결과·진행 중 생성을 우선 재사용한다.
- 같은 요청 식별자의 다른 입력은 충돌로 거절한다. Omni 실행은 tenantId·executionId와 immutable request로 멱등 처리한다.
- Callback/status는 tenant·executionId·audioRef·chunkIndex로 청크를 멱등 반영하고 최종 생성 결과도 한 번 반영한다. 실행·생성 시도를 대조해 이전 시도의 지연 통지가 현재 결과를 덮어쓰지 않게 한다. UI 스크립트와 첫 재생 가능 청크 및 원본 매핑을 저장한 뒤 각 요청·수신자에 전달 대기를 조건부 등록한다.
- 전달 재시도는 수신자별로 같은 결과·deliveryId를 사용한다. 전달별 COMPLETED는 전달 접수 성공이며 단말 수신·재생 완료를 뜻하지 않는다. 자동 요청 전체는 수신자별 전달 결과를 집계하며 일부 전달 실패가 다른 수신자의 전달을 취소하지 않는다.

요청 session이 종료되면 다른 session이나 Push로 자동 전환하지 않는다. 재전송·재조회 정책은 사용자 직접 요청 구현 시 확정한다.

## Failure and Recovery

이번에는 실행·UI Part·청크·유형별 종료 상태의 복구를 적용한다. 아래 Ingress 통지 재시도·다운로드 제한·활성 재생 세션 통지는 Omni 구현 완료 이후 전달 단계에 적용한다.

- Context·정책·권한 검증 실패 시 생성을 시작하지 않는다. 조회 장애와 정상적인 정책 거절을 구분한다.
- LLM 및 TTS 일시 실패는 제한적으로 재시도하고 정책 소진 시 최종 실패로 처리한다. 발신자 음성 실패 시 기본 음성 대체 정책은 후속 프로필·동의 고도화에서 확정한다. D/S 혼합 실행의 유형별 최종 결과를 구분하며 정상 유형은 유지한다.
- 제공할 각 청크와 원본 매핑을 저장하기 전에는 해당 청크를 제공하지 않는다. 전체 생성 완료까지 기다릴 필요는 없다.
- 청크 callback 유실·중복·순서 역전은 status 조회와 청크 순번으로 복구한다. 저장된 스크립트·청크와 전달 대기를 기준으로 Ingress 통지 누락을 재처리한다.
- 최종 실패한 음성 유형은 신규 다운로드를 제한하고 활성 재생 세션에 실패 종료 이벤트를 전달한다. 일시 실패나 Polling timeout은 최종 실패가 아니며 필요 시 일시 이용 불가를 안내한다. 자동 복구 성공 또는 전체 완료로 추가 Push를 발송하지 않는다.
- 스트림 단절은 생성 실패가 아니다. 재연결 시 마지막 완전 수신 청크 이후부터 제공하며 느린 연결이 공유 생성과 다른 수신자를 막지 않게 한다.
- Callback 유실은 동일 executionId의 status로 복구한다. 불확실한 timeout·404나 캐시 저장소 장애를 새 생성의 근거로 사용하지 않는다.
- Orchestrator의 Ingress 통지 실패는 동일 deliveryId로 재시도한다. Push 실패는 Ingress가 복구한다.
- Omni AI Execution Recovery는 미완료 실행을 복구하고, Orchestrator Result Reconciliation은 실행 수락 확인·미반영 스크립트/청크/종료 상태·미완료 Ingress 통지를 복구한다. 최종 종료 전에 결과 목록을 동기화하며 종료된 요청의 미완료 전달도 별도로 추적한다.

## Mobile Playback

최종 재생 정책과 단말별 처리는 Client 책임이다. Client는 음성 준비 알림을 받은 뒤 현재 auto_play 설정과 단말 상태로 자동 재생 여부를 판단하고 중복 자동 재생을 방지한다. auto_play=N이거나 자동 재생이 불가능해도 서버 생성·Push를 차단하지 않으며, 유효한 음성은 수동 재생할 수 있다.

음성 생성·알림·재생은 원본을 읽음 처리하지 않는다. 원본 삭제나 접근 권한 철회 시 서버는 음성 제공을 제한하고 Client는 로컬 삭제 상태를 반영한다.

## Scope

### 이번 적용

- 기존 HTTP 경로를 유지한 라벨 요청 접수·정책·원본 접근 검증
- 현재 제목·본문·본문 형식 Context를 사용하는 Omni v2 비동기 실행 계약
- D/S/A 집계, 재사용·진행 중 유형 제외, 신규 D/S를 하나의 A execution으로 실행
- Omni SpeechParts 생성·보존 설계와 Orchestrator uiParts·유형별 청크의 개별 저장
- callback/status 동일 반영·중복 및 순서 역전 처리·최종 결과 동기화·유형별 성공/실패/취소 분리
- 기존 캐시 식별 기준 유지와 청크 결과 사양 v2 구분

### Omni 구현 완료 이후

- Ingress 결과 통지·수신자별 deliveryId·전달 상태·재시도·Push 연동
- 음성 조회·현재 권한 검증·파일 릴레이·청크 스트리밍·Client 재생 연동

### 후속 고도화

- 발신자·발송 시각·첨부 파일명 Context 확장
- 음성 프로필·사용 동의·S→D 대체 정책
- Context fingerprint·프로필·TTS 모델·언어·포맷별 캐시 식별과 무효화 정책
- 사용자 직접 요청·session 전달·CHAT_MESSAGE adapter

## Non-scope

- 사용자 직접 요청 UI·session 전달 및 채팅 adapter의 실제 구현
- 이미지 콘텐츠 생성 — 향후 확장 대상
- 첨부 파일 내부 분석, 사용자별 음성 모델 학습, 실시간 양방향 음성 대화
- HTTP/2 도입 확정 및 Client 점진 재생 세부 구현; 다중 Omni AI 인스턴스 실행 제어
- 생성 음성을 새 쪽지·채팅으로 발송하는 기능과 Client 재생 세부 구현

## Acceptance Criteria

### 이번 계약·분할 결과 관리

- 기존 라벨 접수·Omni 생성·상태 조회·callback HTTP 경로를 유지하며 v2 계약을 구분한다.
- 제목·본문·본문 형식 Context를 유지하고 S/A에도 profile_ref·profile_version을 보내지 않는다.
- 신규 D/S가 모두 필요하면 A 실행 1회로 확보하고, 한 유형이 유효하거나 진행 중이면 다른 유형만 요청한다.
- Omni는 speechParts를 개별 보존하며 Orchestrator는 uiParts와 청크 메타데이터만 개별 저장한다. ttsText와 전체 스크립트 문자열은 Orchestrator에 저장하지 않는다.
- callback과 status가 동일 반영 경로를 사용하며 중복·순서 역전·불변 데이터 충돌·이전 시도의 지연 통지를 처리한다.
- 대응 UI 텍스트와 0번부터 연속된 유효 청크를 확보한 경우만 부분 제공 가능으로 판단한다.
- 성공한 유형은 UI Part와 모든 청크의 순번·개수·매핑 동기화를 확인하며 불완전한 최종 snapshot은 status로 복구한다.
- D/S 중 한 유형의 실패·취소가 다른 성공 유형을 무효화하지 않으며 재시도 시 실패·만료 유형만 새로 확보한다.
- Ingress 통지·전달 상태·음성 조회·릴레이·스트리밍은 이번 완료 판정에 포함하지 않는다.

### 후속 서비스 통합·고도화 목표

아래는 전체 User Outcome의 완료 기준이며 이번 Orchestrator 변경만으로 충족됐다고 판단하지 않는다.

- 매칭된 라벨의 audio_summary=Y인 수신자가 한 명 이상일 때 auto_play와 무관하게 쪽지별로 한 번 자동 요청하며 기존 쪽지 수신에 영향을 주지 않는다.
- audio_summary=Y·auto_play=N인 수신자도 생성·Push 대상에 포함하고, Client는 자동 재생 없이 수동 재생을 지원한다.
- 적격 수신자 10명이 모두 D이면 D 요청 1회로 결과를 공유하고 수신자별로 Push를 전달한다. D와 S 수신자가 섞이면 A 요청 1회로 필요한 두 유형을 확보하고 각 수신자에게 해당 결과를 전달한다.
- 여러 라벨·요청 재전송·동시 요청이 중복 생성이나 중복 결과 반영을 만들지 않는다.
- 원문에 근거한 기본 음성을 생성하고, 유효한 동의가 있을 때 발신자 음색을 적용한다.
- 생성 음성을 원본과 매핑하고, 유효한 같은 사양의 결과는 생성 없이 재사용한다.
- 라벨 경로에서 D만 생성한 뒤 S 직접 요청이 오면 S를 추가 생성하거나 기존·진행 중 S를 재사용한다. D를 재생성하거나 기존 Push 수신자에게 다시 알리지 않는다. 직접 요청 시점에도 정책·권한·음성 동의를 검증한다.
- Callback 유실을 status로 복구하며 전달 실패로 LLM·TTS를 재실행하지 않는다.
- Client Ingress는 인증·중계를 담당하고 Orchestrator가 파일 제공 권한을 검증한다.
- 권한이 없거나 만료·무효인 음성은 제공하지 않는다.
- Client는 중복 자동 재생을 방지하고 자동 재생이 불가능하면 수동 재생을 지원한다.

### Chunked Delivery Extension Acceptance

- UI 스크립트와 수신자 유형별 첫 재생 가능 청크 저장·매핑 후 Ingress가 MESSAGE_AUDIO_READY를 발송하며 후속 청크·전체 완료로 중복 Push하지 않는다.
- RUNNING 중에도 준비된 연속 청크를 제공하고, 완료 결과는 같은 경로로 순서대로 전송 후 정상 종료한다.
- 최종 생성 상태·부분 제공 상태·청크 상태를 구분하며 성공·실패·취소 종료를 Client까지 전달한다.
- 청크 중복·순서 역전·callback 유실·연결 단절 및 재개에서 누락이나 중복 재생을 방지한다.
- 느린 수신자의 버퍼 상한과 연결 종료가 공유 생성이나 다른 수신자에게 영향을 주지 않는다.

- 정상 Queue 대기 중 중복 enqueue가 없고, 등록 실패 및 프로세스 재시작 후 미완료 작업부터 복구한다.
- 점진 재생과 완료 후 다시 듣기에서 각 파일의 chunkIndex에 대응하는 uiText를 표시하며, D/S 및 캐시 재사용에서도 매핑을 유지한다.
- SCRIPT_READY와 PART_READY 순서 역전에도 최초 통지는 한 번만 수행하고, 최종 실패 시 신규 다운로드 제한 및 활성 세션 실패 통지를 검증한다.
- 최초 Push·최초 재생 가능 시간·전체 생성 시간·재생 중단·분할 길이별 품질과 전달 방식별 요청/연결 비용을 측정한다.

## System Integration Verification

먼저 Omni v2 생성·callback/status와 Orchestrator의 분할 결과 저장·복구 경계를 실제 서비스로 검증한다. Omni 구현 완료 이후 Ingress 통지·음성 조회·릴레이·Client 재생을 연결해 아래 전체 통합을 검증한다.

전체 통합 검증 대상은 `LABEL_MATCHED + MESSAGE + RECIPIENT_PUSH`다. End-to-End Flow의 실제 서비스 경계를 연결하고 requestId·triggerId·executionId·sourceRef·assetId·audioRef·deliveryId를 추적한다. 핵심 호출은 Mock·Stub으로 대체하지 않는다.

개별 Component 구현이나 단위 테스트를 전체 통합 검증 완료로 간주하지 않는다. 실제 실행 환경·버전·검증 결과와 미검증 경계는 검증 시 기록한다.

## Current Design Gap

- GPT-SoVITS V2 이용 조건, 참조 음성 품질 및 생성 성능, 최종 제공 포맷
- 재시도 횟수·Polling 주기·결과 보존 기간·실행 소유권 만료 기준의 운영값 및 Omni v2 유형별 종료 계약 상호운용 검증
- 적격 라벨 설정 snapshot과 다중 라벨의 Voice Type 충돌 규칙
- 후속 Context·프로필·모델별 생성 사양 식별, 캐시·파일 보존 및 동의 철회 시 폐기 정책
- HTTP/2 스트림의 media type·청크 framing·오디오 초기화/재생 형식, 청크 크기와 생성 지연
- 확정한 v2 callback/status 및 현재 유지 endpoint의 실제 Omni 연동 검증, 다중 인스턴스 조회 부하, 후속 연결별 버퍼·타임아웃 상한
- Omni의 생성 시도별 논리 audioRef 할당과 실패·재시도 시 식별자·청크 격리 통합 검증
- Push adapter와 기존 Result Router의 연계, 향후 직접 요청·채팅 계약

## Related Documents

- [Common AI Task Contract](../decisions/007-ai-task-contract.md)
- [AI Execution and Context Identifier Separation](../decisions/004-ai-execution-and-context-identifiers.md)
- [Session Registry Based AI Result Routing](../decisions/001-session-registry-result-routing.md)
- [Durable Asynchronous AI Execution and Result Reconciliation](../decisions/008-durable-asynchronous-ai-execution-and-result-reconciliation.md)
- [AI Orchestrator Result Router](../components/ai-orchestrator/result-router.md)
