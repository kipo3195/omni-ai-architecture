# 06. Message Audio Summary


## User Outcome

쪽지 수신 시 매칭된 라벨 중 `audio_summary=Y`인 라벨이 있으면 음성 요약을 제공한다. 생성·Push 대상 선정은 auto_play와 무관하며, 자동 재생 여부는 Client가 판단한다. 사용자는 원문을 보기 어려운 상황에서도 발신자, 주요 업무, 회신·후속 조치와 마감 일정을 확인할 수 있다.

발신자의 유효한 음성 프로필과 사용 동의가 있으면 발신자 음색을 적용하고, 그렇지 않으면 기본 음성을 사용한다.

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
   └─ 없음: 없는 유형만 Omni AI 비동기 실행 → 요약·TTS·음색 변환 → 파일 저장
→ callback 또는 status 조회로 생성 결과 반영
→ 원본–음성 매핑 및 전달 결과 저장
→ 적격 수신자별 해당 음성 결과 선택
→ Client Ingress → Mobile Push Service → Client: MESSAGE_AUDIO_READY
→ Client → Client Ingress → AI Orchestrator: 음성 조회·제공 권한 검증
→ 별도 파일 제공 경로로 다운로드 → Client 재생
```

향후 사용자 직접 요청도 같은 조회·생성 흐름을 사용하며, 라벨과 무관하게 요청 시점의 사용자 음성 설정 또는 명시적으로 선택한 D/S 유형을 기준으로 처리한다. 라벨 경로에서 D만 생성했더라도 이후 S 직접 요청 시 S 결과가 없으면 그 시점에 S를 추가 생성한다. 결과는 Push 대신 요청 session의 현재 connection으로 전달하고 기존 Push 수신자에게 다시 알리지 않는다.

### Client Ingress Trigger Dispatch

초기 구현은 별도 후보 Map 대신 쪽지 처리 객체에 불변 AI 실행 후보를 연결해 기존 DB 작업 큐까지 전달한다. DB 저장 전에 요청하면 Orchestrator의 원본·수신 권한 조회가 저장보다 먼저 실행될 수 있으므로 다음 순서를 따른다.

- 공통 라벨 매칭 단계에서 audio_summary=Y인 수신자를 auto_play와 무관하게 생성·Push 후보에 포함한다. 쪽지별 요청 식별자와 적격 수신자 목록·수신자별 라벨 설정·음성 옵션 snapshot을 구성하고 D/S/A를 집계한다. DB 큐 등록 전에 구성을 완료하고 기존 Client 패킷·JSON에는 포함하지 않는다.
- 일반 TCP·WebSocket·예약 발송 모두 원본과 수신 정보가 저장되고, 트랜잭션 사용 시 commit까지 완료되어 Message Query Port에서 조회 가능한 시점에 AI 호출 큐로 전달한다. 예약 등록 시에는 요청하지 않는다.
- DB 완료 처리는 큐 적재까지만 수행하고, Orchestrator HTTP 호출은 별도 AI 작업 스레드에서 수행한다. 다중 DB 저장 시에는 조회 기준 저장소와 적재 주체를 정해 중복 적재를 제어한다.
- 별도 후보 Map의 TTL 정리 스케줄러는 두지 않는다. AI 큐 적재 실패·요청 만료를 구분해 기록하고 재시도 시 같은 식별자와 snapshot을 유지한다. 인메모리 전달은 재시작 복구를 보장하지 않으며, 보장이 필요하면 영속 전송 대기/outbox를 별도 설계한다.

## Responsibility

| Component | Responsibility |
| --- | --- |
| Message owner | 쪽지 저장·수신, 라벨별 실행 조건 확정, 적격 수신자·음성 유형 집계, 원본 Context·권한 제공 |
| Client Ingress | 사용자 인증, Client용 API·내부 호출 중계, trusted routingRef 구성, Push·Client 전달 연계 |
| AI Orchestrator | 정책·권한, 실행·전달 Lifecycle, 원본–음성 매핑·캐시, 실행 요청, callback/status 복구, 파일 제공 판단 |
| Omni AI Server | durable 실행 접수, LLM 요약, TTS·음색 변환 연계, 파일·실행 결과 저장과 callback |
| TTS / OpenVoice Server | 기본 음성 합성 및 발신자 음색 변환 |
| Voice Profile Storage | 참조 음성·프로필 버전·동의 정보 관리 |
| Audio Storage / 파일 제공 계층 | 음성 파일 저장·전송·보존·삭제. 실제 전송 방식은 별도 확정 |
| Mobile Push Service | 음성 준비 알림 발송 |
| Mobile Client | 파일 수신, 최종 재생 판단 및 중복 재생 방지 |

Ingress는 생성 예약·실행·캐시 선택·파일 제공 권한을 판단하지 않는다. 해당 업무 판단은 Orchestrator가 소유한다.

## Contracts

아래는 설계 계약이며, USER_REQUESTED와 session 전달은 후속 구현 범위다.

### Trigger Request

```text
POST /api/v1/message-audio-summaries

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

`userId`·`recipients`·`routingRef`를 제외한 Trigger 필드는 공통 필수다. LABEL_MATCHED는 recipients가 필수이며 최상위 userId는 생략한다. 각 수신자의 eligibleLabelIds는 Message owner가 확정한 적격 라벨 목록으로, 비어 있지 않은 matchedLabelIds의 부분집합이다. 수신자별 voiceType은 해당 적격 라벨에서 결정하며, audioOptions.voiceType은 수신자별 유형을 집계한 D/S/A와 일치해야 한다. 이 경로의 routingRef는 생략 또는 null이다.

USER_REQUESTED는 인증된 userId와 routingRef가 필수이며 recipients와 라벨 목록을 요구하지 않는다. audioOptions.voiceType에는 요청 시점의 사용자 음성 설정 또는 명시적으로 선택한 D/S를 전달한다. routingRef의 하위 필드 중 connectionType만 선택 항목이며, 전달 대상을 특정 연결 종류로 제한할 때 사용한다.

식별 정보와 수신자 목록은 신뢰 가능한 Messenger 처리 결과와 인증 context에서 구성한다. routingRef가 있으면 최상위 tenantId·userId와 일치해야 하며, tenant가 다른 수신자·중복 사용자·잘못된 유형 조합은 거절한다. 접수 성공의 HTTP 202는 생성 완료를 의미하지 않는다.

### Message Context and Voice Profile

Orchestrator는 Message Query Port에서 제목·본문·발신자·수신자·발송 시각·첨부 파일명을 조회한다. 첨부 파일 내부는 분석하지 않는다. Context는 실행 단위로 고정하며 원본 버전 또는 정규화한 입력 fingerprint를 저장한다.

음성 프로필은 tenant·사용자별 참조 음성, profileRef·version, 활성 상태와 사용 동의를 관리한다. 합성 직전에 사용 가능 여부를 확인하며, 참조 음성과 화자 특징은 일반 Client에 제공하지 않는다.

### AI Task and Result

```text
POST /ai/v1/message-audio-summaries/generate
X-Tenant-Id: <tenantId>

execution_id
tenant_id
task_type: MESSAGE_AUDIO_SUMMARY
contract_version: 1
input
  request_id
  message
    message_ref
    sender_id
    sender_name
    subject
    body
    sent_at
    attachment_names[]
  voice
    type: D | S | A                 # 캐시·진행 중 실행을 제외한 생성 필요 유형
    profile_ref                    # S 또는 A에서 필수
    profile_version                # S 또는 A에서 필수
  audio_options
    language: ko
    format: mp3
```

```text
result
  messageRef
  summary
  speechText
  audio[]                          # 요청 유형별 결과. A이면 D/S 결과
    requestedVoiceType: D | S
    audioRef
    format
    durationMs
    sizeBytes
    voiceType: D | S                # 실제 생성 유형
    voiceProfileVersion            # 실제 S 음성일 때 제공
    expiresAt
  generatedAt
```

Orchestrator는 요청 D/S/A를 유형별로 조회하고 캐시나 진행 중 실행으로 충족하지 못하는 유형만 Omni AI Server에 요청한다. 예를 들어 A 요청에서 D가 이미 있으면 S만 요청하며, 둘 다 없으면 A로 요청한다. 수신자 목록은 Omni AI Server에 전달하지 않는다.

profile_ref·profile_version은 S 또는 A 생성에서 필수이며 D에서는 생략한다. 유효한 발신자 프로필·동의가 없으면 Orchestrator가 정책에 따라 D로 전환한다. 결과의 requestedVoiceType과 실제 voiceType을 구분하고 전환 내역을 저장하며, S 요청을 D로 제공했더라도 이를 S 캐시 적중으로 간주하지 않는다.

비동기 실행은 [공통 Durable Execution 계약](../decisions/008-durable-asynchronous-ai-execution-and-result-reconciliation.md)을 따른다.

```text
ACCEPTED → RUNNING → SUCCEEDED | FAILED | CANCELLED

GET /ai/v1/message-audio-summaries/executions/{executionId}
POST /api/v1/message-audio-summaries/{requestId}/execution-results

Callback
  eventId
  tenantId
  executionId
  taskType: MESSAGE_AUDIO_SUMMARY
  contractVersion: 1
  status
  result                           # SUCCEEDED에서 필수
  failureReason                    # FAILED에서 필수
```

Callback과 status는 같은 결과 처리 경로를 사용한다. Orchestrator는 저장된 tenant·executionId와 대조하고, 자신의 metadata에서 원본·요청 사용자 또는 수신자별 전달 대상을 복원한다.

### Push Payload

```json
{
  "type": "MESSAGE_AUDIO_READY",
  "data": {
    "schema_version": 1,
    "delivery_id": "DELIVERY001",
    "message_ref": "MSG001",
    "audio_ref": "AUDIO001",
    "expires_at": "2026-12-02T09:00:00Z"
  }
}
```

Push에는 원문·요약·음성 파일을 포함하지 않는다. 수신자별 voiceType에 대응하는 audioRef를 전달하며, 같은 유형의 수신자는 같은 audioRef를 공유한다. 수신자별 stable deliveryId로 재전송과 중복 처리를 연결한다.

### Audio Download

```text
Client → Client Ingress → AI Orchestrator
GET /api/v1/message-audio-summaries/audio/{audioRef}
```

Client용 API는 Ingress가 인증 후 중계한다. Orchestrator는 audioRef의 원본 매핑, 현재 사용자의 원본 접근 권한, 음성 정책과 파일 유효기간을 검증한다. tenantId·userId는 Ingress의 검증된 인증 context를 사용한다.

다운로드에는 요청 당시 routingRef나 Push 수신 이력이 필요하지 않다. 직접 요청에서 재사용한 audioRef도 같은 API를 사용한다. 파일 부재·만료 시 생성은 별도 요청으로 처리한다.

실제 파일 전송 서버와 방식은 별도 확정한다. API 요청 경로가 파일 데이터까지 Orchestrator를 통과해야 한다는 의미는 아니다.

## Audio Mapping and Cache

Orchestrator가 `sourceRef ↔ assetId ↔ audioRef`를 영속 관리한다. 같은 원본에도 음성·생성 사양에 따라 여러 결과가 연결될 수 있다.

신규 생성과 기존 결과 제공 모두 사용자별로 `Global → Feature → User` 순으로 AI 정책을 평가하고 현재 원본 접근 권한을 확인한다. 라벨 경로에서는 검증을 통과한 수신자의 필요 유형만 생성하고 해당 수신자에게만 전달한다. 검증 후 남은 수신자 기준으로 필요 음성 유형을 재집계하며, A 요청에서 S 수신자가 모두 제외되면 D로 축소한다.

재사용 기준은 다음과 같다.

```text
tenantId + sourceRef + 원본 Context 버전/fingerprint + 생성 사양
```

생성 사양에는 요약 규칙·계약 버전, 음성 유형(D/S)·프로필 버전, TTS 모델·언어·포맷을 반영한다. A는 요청 집계 값이며 별도 음성 유형이나 캐시 키가 아니다. userId·triggerType과 요청·전달 식별자는 제외하므로 같은 Context·생성 사양의 결과를 수신자 간 및 직접 요청에서도 재사용할 수 있다. 사용자별 Context나 생성 사양이 다르면 공유하지 않는다.

- 유효한 READY 결과는 LLM·TTS 호출 없이 제공한다.
- 동일 사양이 생성 중이면 기존 실행에 합류하며, 생성 시작은 원자적으로 제어한다.
- 원본 변경·파일 만료·권한 또는 음성 동의 철회가 있으면 재사용을 제한한다.
- S 실패로 생성한 D 음성은 실제 사양으로 기록하며 S 결과로 재사용하지 않는다.

라벨 경로에서 D만 생성한 뒤 사용자가 S로 직접 요청하면 D의 존재만으로 요청을 완료하지 않는다. 유효한 S가 있으면 재사용하고, S가 생성 중이면 해당 실행을 기다리며, 없으면 현재 정책·권한·발신자 동의를 검증한 뒤 S를 추가 생성한다. 기존 D는 유지하고 재생성하지 않으며, 유효한 기존 요약·speechText는 재사용할 수 있다. S를 먼저 생성한 뒤 D를 요청하는 경우도 같은 유형별 조회 규칙을 적용한다. 설정 변경만으로는 생성하지 않으며 실제 직접 요청 시 평가한다.

재사용은 동일 tenant 내에서만 허용한다. 여러 requestId·수신자가 진행 중인 하나의 executionId를 공유하고, 완료 후 같은 유형의 assetId·audioRef를 참조할 수 있다. 한 요청이 D/S별로 서로 다른 기존·신규 executionId와 연결될 수도 있다.

요청 Lifecycle과 수신자별 전달 상태·deliveryId는 별도로 관리한다. 캐시 적중 시 새 Omni 실행을 만들지 않으며, 기존 asset과 그 원본 생성 executionId를 추적한다. 한 수신자의 전달 실패는 공유 음성 결과와 다른 수신자의 전달 상태를 변경하지 않는다.

## AI Workflow

```text
쪽지 Context 정규화
→ LLM 요약 및 speechText 검증
→ 한국어 기본 TTS
→ S가 필요하면 OpenVoice 음색 변환
→ 요청 유형에 따라 D/S MP3 저장 및 유형별 결과 반환
```

요약은 발신자·주요 업무·회신·후속 조치·명시된 마감·첨부 파일명을 중심으로 생성한다. 원문에 없는 내용을 만들거나 파일명으로 첨부 내용을 추론하지 않는다. 초기 재생 길이 목표는 10~20초다.

음색 변환 POC는 OpenVoice V2와 한국어 Base TTS를 조합하고 약 30초 참조 음성으로 발음·음색 유사도·생성 지연을 검증한다. 사용자별 모델 학습은 포함하지 않는다. 생성 음성임을 Client에서 안내할 수 있어야 한다.

## State and Idempotency

```text
DETECTED → PROCESSING → DELIVERY_PENDING → COMPLETED
종료·실패: BLOCKED_BY_POLICY | EXPIRED | FAILED | CANCELLED | DELIVERY_FAILED
캐시 적중: DETECTED → DELIVERY_PENDING
```

- 요청 Lifecycle과 원본·asset·실행·전달 연결을 영속화한다.
- 라벨 자동 요청은 tenant·원본·feature·triggerType으로 중복을 방지한다. 생성은 원본·Context·유형별 생성 사양을 기준으로 중복을 방지한다.
- 직접 요청의 재전송은 requestId로 멱등 처리한다. 새 requestId도 기존 결과·진행 중 생성을 우선 재사용한다.
- 같은 요청 식별자의 다른 입력은 충돌로 거절한다. Omni 실행은 tenantId·executionId와 immutable request로 멱등 처리한다.
- Callback/status는 생성 execution의 유형별 결과를 한 번 반영하고 해당 결과를 기다리는 각 요청·수신자에 조건부 반영한다. 결과·원본 매핑을 저장한 뒤 수신자별 전달을 진행한다.
- 전달 재시도는 수신자별로 같은 결과·deliveryId를 사용한다. 전달별 COMPLETED는 전달 접수 성공이며 단말 수신·재생 완료를 뜻하지 않는다. 자동 요청 전체는 수신자별 전달 결과를 집계하며 일부 전달 실패가 다른 수신자의 전달을 취소하지 않는다.

요청 session이 종료되면 다른 session이나 Push로 자동 전환하지 않는다. 재전송·재조회 정책은 사용자 직접 요청 구현 시 확정한다.

## Failure and Recovery

- Context·정책·권한 검증 실패 시 생성을 시작하지 않는다. 조회 장애와 정상적인 정책 거절을 구분한다.
- LLM 검증 또는 기본 TTS 실패는 실행 실패로 처리한다. 발신자 음색 변환 실패는 정책에 따라 기본 음성을 사용한다.
- 파일과 원본 매핑을 저장하기 전에는 정상 결과로 제공하지 않는다.
- Callback 유실은 동일 executionId의 status로 복구한다. 불확실한 timeout·404나 캐시 저장소 장애를 새 생성의 근거로 사용하지 않는다.
- Push·session 전달 실패는 저장된 결과만 재전송한다.

## Mobile Playback

최종 재생 정책과 단말별 처리는 Client 책임이다. Client는 음성 준비 알림을 받은 뒤 현재 auto_play 설정과 단말 상태로 자동 재생 여부를 판단하고 중복 자동 재생을 방지한다. auto_play=N이거나 자동 재생이 불가능해도 서버 생성·Push를 차단하지 않으며, 유효한 음성은 수동 재생할 수 있다.

음성 생성·알림·재생은 원본을 읽음 처리하지 않는다. 원본 삭제나 접근 권한 철회 시 서버는 음성 제공을 제한하고 Client는 로컬 삭제 상태를 반영한다.

## Scope

- 쪽지 라벨 기반 자동 실행과 향후 직접 요청·채팅 확장을 위한 경계 설계
- 본문·첨부 파일명 기반 요약, 기본 TTS 및 발신자 음색 변환 POC
- 비동기 실행·원본 매핑·캐시·Push·인증 기반 음성 조회
- 음성 프로필과 사용 동의 관리

## Non-scope

- 사용자 직접 요청 UI·session 전달 및 채팅 adapter의 실제 구현
- 이미지 콘텐츠 생성 — 향후 확장 대상
- 첨부 파일 내부 분석, 사용자별 음성 모델 학습, 실시간 음성 스트리밍
- 생성 음성을 새 쪽지·채팅으로 발송하는 기능과 Client 재생 세부 구현

## Acceptance Criteria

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

## System Integration Verification

초기 검증 대상은 `LABEL_MATCHED + MESSAGE + RECIPIENT_PUSH`다. End-to-End Flow의 실제 서비스 경계를 연결하고 requestId·triggerId·executionId·sourceRef·assetId·audioRef·deliveryId를 추적한다. 핵심 호출은 Mock·Stub으로 대체하지 않는다.

개별 Component 구현이나 단위 테스트를 전체 통합 검증 완료로 간주하지 않는다. 실제 실행 환경·버전·검증 결과와 미검증 경계는 검증 시 기록한다.

## Current Design Gap

- Base TTS·OpenVoice 조합, 이용 조건, 참조 음성 품질 및 생성 성능
- 적격 라벨 설정 snapshot과 다중 라벨의 Voice Type 충돌 규칙
- 원본·생성 사양 식별, 매핑 저장소, 캐시·파일 보존 및 동의 철회 시 폐기 정책
- 실제 파일 전송 방식과 Client용 응답 형식
- Push adapter와 기존 Result Router의 연계, 향후 직접 요청·채팅 계약

## Related Documents

- [Common AI Task Contract](../decisions/007-ai-task-contract.md)
- [AI Execution and Context Identifier Separation](../decisions/004-ai-execution-and-context-identifiers.md)
- [Session Registry Based AI Result Routing](../decisions/001-session-registry-result-routing.md)
- [Durable Asynchronous AI Execution and Result Reconciliation](../decisions/008-durable-asynchronous-ai-execution-and-result-reconciliation.md)
- [AI Orchestrator Result Router](../components/ai-orchestrator/result-router.md)
