# MeloTTS 한국어 음성 생성 및 오프라인 성능 검증

-   검증일: 2026-12-04
-   상태: 한국어 오프라인 단일 요청 및 장문 기초 검증 완료 / 장문 반복·동시 요청·OpenVoice 검증 예정

## 1. Background & Objective

기업용 메신저에서 쪽지 및 업무 보고서의 요약 내용을 음성으로 제공하기 위해 MeloTTS를 검증한다. 고객사 폐쇄망 배포를 고려하여 외부 API 없이 CPU 환경에서 음성을 생성할 수 있는지 확인하고, 향후 OpenVoice 음성 복제 및 분할 생성 Pipeline 설계의 기준 성능을 확보한다.

검증 질문은 다음과 같다.

-   한국어 음성을 CPU 기반 Docker 환경에서 생성할 수 있는가?
-   최초 생성 지연의 원인은 CPU 추론인가, 모델 다운로드 및 초기화인가?
-   모델을 사전에 확보하면 외부 네트워크 없이 실행할 수 있는가?
-   음성 생성 속도가 재생 속도보다 빠른가?
-   장문을 분할 생성하여 최초 재생 대기 시간을 줄일 수 있는가?

## 2. Test Environment

| 항목 | 설정 |
| --- | --- |
| 호스트 | Apple Silicon Mac mini (정확한 칩 모델 미확인) |
| Docker 이미지 | `melotts`, linux/arm64 |
| 호스트 아키텍처 | arm64 |
| Docker 가용 CPU | 12 |
| Docker 가용 메모리 | 8,321,232,896 bytes (약 7.75 GiB) |
| Python (컨테이너) | 3.9.25 |
| TTS | MeloTTS, KR, CPU, speed=1.0 |
| BERT | `kykim/bert-kor-base` |
| 초기 PyTorch 설정 | intra-op 12 / inter-op 12 |
| 최종 PyTorch 설정 | intra-op 4 / inter-op 1 |
| 최종 네트워크 | `--network none` |
| 출력 | WAV, 호스트 `tts-evaluation/` |

Mac 네이티브 MPS와 Docker CPU 실행은 별개 환경이다. 이번 검증에서는 GPU/MPS를 사용하지 않았으며, Linux NVIDIA GPU 성능도 측정하지 않았다. 라이브러리의 정확한 버전 및 이미지 digest는 별도 기록이 필요하다.

## 3. Test Data & Metrics

입력 문장 (공백 및 문장부호 포함 89자):

> 김훈 대리가 신한금융그룹 스윙챗 전화이력 건수 조회 API를 안내했습니다. 현재 테스트 데이터는 에이 에이 계정에만 있어, API 응답도 해당 계정 기준입니다.

MeloTTS 내부 분할 결과:

1.  김훈 대리가 신한금융그룹 스윙챗 전화이력 건수 조회 API를 안내했습니다.
2.  현재 테스트 데이터는 에이 에이 계정에만 있어,
3.  API 응답도 해당 계정 기준입니다.

| 지표 | 정의 |
|---|---|
| Model Load Time | `TTS(...)` 생성자 실행 시간. Python import 및 컨테이너 시작 제외 |
| Cold Synthesis Time | 동일 프로세스 최초 `tts_to_file()` 실행 시간. BERT lazy initialization 및 필요한 경우 다운로드 포함 |
| Warm Synthesis Time | 동일 모델 인스턴스의 후속 `tts_to_file()` 실행 시간 |
| Audio Duration | WAV frame count / sample rate |
| RTF (Real-Time Factor) | 생성 시간(초) / 음성 재생 시간(초). 1 미만이면 재생보다 빠른 생성 |

`tts_to_file()` 측정에는 텍스트 전처리, BERT feature 추출, TTS 추론, WAV 저장 등이 포함된다. 순수 신경망 forward 시간만을 의미하지 않는다.

## 4. Troubleshooting History

### 4.1 초기 실행 및 비정상적인 지연

매 실행마다 `docker run --rm`으로 새로운 컨테이너를 생성하고 단일 문장을 합성했다.

| 실행 | 모델 로딩 | 음성 생성 |
| --- | --- | --- |
| 초기 1 | 957 ms | 40,376 ms |
| 초기 2 | 미기록 | 38,336 ms |
| 초기 3 | 974 ms | 276,543 ms |

동일 문장임에도 생성 시간이 약 38초에서 276초까지 변동했다. 초기에는 CPU 성능, Docker 가상화, 스레드 과다 사용 등을 의심했다. 이 수치들은 다운로드 여부를 통제하지 않았으므로 순수 추론 성능으로 사용할 수 없다.

### 4.2 아키텍처 및 CPU 확인

``` bash
docker image inspect melotts --format '{{.Os}}/{{.Architecture}}'
uname -m
docker info --format 'CPUs={{.NCPU}}, Memory={{.MemTotal}}'
docker run --rm melotts python -c 'import os, torch; print(os.cpu_count(), torch.get_num_threads(), torch.get_num_interop_threads())'
```

이미지는 linux/arm64, 호스트는 arm64였다. amd64 에뮬레이션 가설은 배제했다. PyTorch 스레드 수는 12/12였으며, 이후 4/1로 제한하여 반복 측정했다. 스레드 제한 자체의 개선 효과는 아직 독립적으로 검증하지 않았다.

`ffprobe`가 설치되지 않아 WAV 길이는 Python 표준 라이브러리 `wave`로 측정했다. `docker exec`에는 실제 컨테이너 이름을 사용해야 하며, `--rm` 컨테이너는 종료 후 접근할 수 없다. 반복 테스트에 `--name melotts-benchmark`를 부여했다.

### 4.3 BERT 다운로드 병목 발견

진행률이 `0/3`에서 오래 정체되고 Hugging Face 다운로드 경고가 나타났다. 실행 중 `docker stats`에서는 CPU 16.95%, 메모리 1.322 GiB / 7.75 GiB, 누적 네트워크 수신 82.9 MB가 관측됐다. 단일 시점의 CPU 및 누적 네트워크 수치만으로 병목을 확정하지는 않았다.

``` bash
docker exec melotts-benchmark du -sh /root/.cache/huggingface
docker exec melotts-benchmark find /root/.cache/huggingface -name '*.incomplete' -exec ls -lh {} \;
```

캐시 용량은 1.6 GB였고, `models--kykim--bert-kor-base/blobs/`에 355 MB의 `.incomplete` 파일이 존재했다. 최초 합성 시 한국어 BERT가 지연 로딩되며 모델 다운로드가 발생한다는 가설을 뒷받침했다.

동일 프로세스에서 3회 생성한 결과:

| Run | 생성 시간(ms) | 재생 시간(s) | RTF |
| --- | --- | --- | --- |
| 1 (Cold, 온라인) | 55,795 | 13.49 | 4.136 |
| 2 (Warm) | 2,862 | 13.59 | 0.211 |
| 3 (Warm) | 2,823 | 13.78 | 0.205 |

모델 로딩은 755 ms였다. 최초 실행 이후 약 2.8초로 감소하여 모델 다운로드 및 초기화가 주요 지연 요인임을 확인했다.

### 4.4 캐시 복사 실패 및 오프라인 실행 오류

`--rm` 실행 방식에서는 컨테이너 writable layer에 다운로드된 캐시가 종료 시 유실된다. 이를 방지하기 위해 실행 중 다음 명령으로 복사했다.

``` bash
mkdir -p "$PWD/hf-cache"
docker cp melotts-benchmark:/root/.cache/huggingface/. "$PWD/hf-cache/"
```

복사 성공 메시지(1.25 GB)가 출력되었으나, 캐시의 완전성을 보장하지는 않았다. 이후 캐시를 bind mount하고 네트워크를 차단했다.

먼저 영어 모델(EN-US)을 실행했으나 `bert-base-uncased/resolve/main/tf_model.h5`에 대한 HEAD 요청에서 DNS 오류가 발생했다. 영어는 한국어와 다른 BERT 모델을 사용한다. 이어 한국어에서도 `kykim/bert-kor-base/resolve/main/tf_model.h5`에 대한 HEAD 요청으로 동일한 오류가 발생했다.

호출 경로: `tts_to_file` → `get_text_for_tts_infer` → `get_bert` → `korean.get_bert_feature` → `japanese_bert.get_bert_feature` → `AutoModelForMaskedLM.from_pretrained` → `has_file` → `requests.head`.

초기에는 Transformers의 오프라인 처리 문제를 의심하여 로컬 snapshot 경로 직접 지정 및 `local_files_only=True` 적용을 대안으로 검토했다. 그러나 먼저 캐시 파일을 확인했다.

``` bash
ls -lhL hf-cache/hub/models--kykim--bert-kor-base/snapshots/*/
find hf-cache -name '*.incomplete'
```

실제 snapshot에는 `config.json`(725 B), `tokenizer_config.json`(80 B), `vocab.txt`(336 KiB)만 존재했다. `pytorch_model.bin` 또는 `model.safetensors`가 누락되어 있었다. 복사 시점이 다운로드 완료 전이었을 가능성이 높다. 정확한 복사 시점은 별도 기록되지 않았다.

### 4.5 해결: 영구 캐시를 마운트한 상태에서 모델 확보

네트워크가 허용된 환경에서 한국어 BERT 모델 및 tokenizer를 다운로드했다.

``` bash
mkdir -p "$PWD/hf-cache" "$PWD/tts-evaluation"
docker run --rm --name melotts-model-prepare \
  -v "$PWD/hf-cache:/root/.cache/huggingface" \
  melotts python -c '
from transformers import AutoModelForMaskedLM, AutoTokenizer
model_id = "kykim/bert-kor-base"
print("Downloading tokenizer...", flush=True)
tokenizer = AutoTokenizer.from_pretrained(model_id)
print("Downloading BERT model...", flush=True)
model = AutoModelForMaskedLM.from_pretrained(model_id)
print("Model preparation completed", flush=True)
'
```

`config.json`, `tokenizer_config.json`, `vocab.txt`, `pytorch_model.bin`을 확보한 후 오프라인 실행에 성공했다. MeloTTS/Transformers 소스 수정은 필요하지 않았다. 빈 호스트 캐시를 마운트하면 이미지 내부 캐시가 가려질 수 있으므로 필요한 다른 모델 파일도 확보해야 한다.

## 5. Reproduction: 최종 오프라인 벤치마크

``` bash
docker run --rm \
  --name melotts-benchmark \
  --network none \
  -e HF_HUB_OFFLINE=1 \
  -e TRANSFORMERS_OFFLINE=1 \
  -v "$PWD/tts-evaluation:/output" \
  -v "$PWD/hf-cache:/root/.cache/huggingface" \
  melotts python -c "
from time import perf_counter
import torch
import wave

torch.set_num_threads(4)
torch.set_num_interop_threads(1)
from melo.api import TTS

model_start = perf_counter()
model = TTS(language='KR', device='cpu')
model_ready = perf_counter()
speaker_id = model.hps.data.spk2id['KR']
print(f'model_load_ms={(model_ready-model_start)*1000:.0f}', flush=True)

text = '김훈 대리가 신한금융그룹 스윙챗 전화이력 건수 조회 API를 안내했습니다. 현재 테스트 데이터는 에이 에이 계정에만 있어, API 응답도 해당 계정 기준입니다.'

for i in range(3):
    path = f'/output/offline_kr_{i+1}.wav'
    start = perf_counter()
    model.tts_to_file(text, speaker_id, path, speed=1.0)
    elapsed = perf_counter() - start
    with wave.open(path, 'rb') as w:
        duration = w.getnframes() / w.getframerate()
    print(f'run={i+1}', flush=True)
    print(f'synthesis_ms={elapsed*1000:.0f}', flush=True)
    print(f'audio_sec={duration:.2f}', flush=True)
    print(f'rtf={elapsed/duration:.3f}', flush=True)
"
```

## 6. Measurement: 최종 결과

| 지표 | 온라인 | 오프라인 |
| --- | --- | --- |
| TTS 모델 로딩(ms) | 755 | 329 |
| Cold 생성(ms) | 55,795 | 4,434 |
| Warm 1(ms) | 2,862 | 2,977 |
| Warm 2(ms) | 2,823 | 2,869 |
| Warm 평균(ms) | 2,842.5 | 2,923 |
| Warm 평균 RTF (로그 기준) | 0.208 | 0.2155 |

오프라인 원본 측정값:

| Run | synthesis_ms | audio_sec | rtf |
| --- | --- | --- | --- |
| 1 | 4434 | 13.57 | 0.327 |
| 2 | 2977 | 13.59 | 0.219 |
| 3 | 2869 | 13.52 | 0.212 |

-   Cold 생성 지연 감소: `(55.795 - 4.434) / 55.795 × 100 = 92.05%` (다운로드 포함 실행과 캐시 확보 후 실행의 관측 비교).
-   오프라인 Warm 평균 생성: `(2.977 + 2.869) / 2 = 2.923초`.
-   오프라인 Warm 평균 재생: `(13.59 + 13.52) / 2 = 13.555초`.
-   실시간 재생 대비 생성 속도: `13.555 / 2.923 ≈ 4.64배`.
-   오프라인 Warm은 온라인 Warm보다 약 2.8% 느렸으나, 표본이 각각 2회뿐이므로 유의미한 성능 차이로 판단하지 않는다.

### 한국어 장문 추가 테스트

한국어 입력을 442자와 993자로 늘려 오프라인 생성 성능을 추가 측정했다. 각 입력은 1회 실행했으며, Cold/Warm 여부는 별도 기록되지 않았다.

| 출력 파일 | 글자 수 | run | synthesis_ms | audio_sec | rtf |
| --- | --- | --- | --- | --- | --- |
| `offline_kr_1.wav` | 993 | 1 | 47118 | 192.16 | 0.245 |
| `offline_kr_2.wav` | 442 | 1 | 20790 | 86.84 | 0.239 |

993자는 약 47.1초, 442자는 약 20.8초에 생성됐으며, 두 경우 모두 RTF가 1 미만으로 재생보다 약 4.1~4.2배 빠르게 생성됐다. 단일 측정이므로 장문 성능의 일반화에는 반복 검증이 필요하다. 파일명은 기존 89자 테스트와 중복되므로 입력 길이로 결과를 구분한다.

### Assertion

| 검증 항목 | 결과 |
| --- | --- |
| ARM64 Docker CPU 실행 | PASS |
| 한국어 WAV 생성 | PASS |
| 캐시 확보 후 네트워크 완전 차단 실행 | PASS |
| 동일 프로세스 Warm 생성 3초 이내 (이번 2회) | PASS |
| Warm RTF 1 미만 | PASS |
| 영어 오프라인 실행 | 미완료 (이전 실패) |
| 음성 품질에 대한 정량 평가 | 미검증 |

Python 3.9 EOL, `resume_download`, `weight_norm` deprecation 경고는 실행을 차단하지 않았다. BERT의 `cls.seq_relationship` 가중치 미사용 경고도 이번 실행에서는 치명적이지 않았다. 운영 배포 전 의존성 버전 고정, 지원 Python 버전 검토 및 보안 검토가 필요하다.

## 7. Design Implications

### 7.1 모델 상주 및 서비스 워밍업

배포 시 모델 파일을 사전 확보하고 서비스 시작 시 TTS 모델을 로딩한다. 짧은 한국어 문장으로 워밍업하여 BERT 초기화까지 완료한 뒤 readiness를 활성화한다. 모델 인스턴스는 요청마다 생성하지 않고 프로세스 내에서 재사용한다.

``` python
model = TTS(language="KR", device="cpu")
speaker_id = model.hps.data.spk2id["KR"]
model.tts_to_file("음성 생성 서비스 초기화입니다.", speaker_id, "/tmp/warmup.wav")
# 성공 후 READY 전환
```

초기화 실패 시 요청 수신을 시작하지 않는다. 실제 폐쇄망 배포에서는 모델 파일 및 버전을 명시적으로 관리하고 체크섬과 이미지 digest를 기록하는 방식을 고려한다. 멀티 워커 사용 시 모델 중복 메모리와 CPU 경합을 검증해야 한다.

### 7.2 장문 분할 생성 Pipeline (설계 가설)

1,000자 보고서를 한 번에 생성하면 전체 WAV가 완성될 때까지 사용자가 기다려야 한다. 대신 문장 경계를 기준으로 약 200자씩 5개로 분할하여 첫 번째 파일을 먼저 제공하고, 클라이언트가 재생하는 동안 서버가 다음 파일을 순차 생성하는 구조를 고려한다.

89자 Warm 결과를 선형 외삽한 예상치:

| 길이 | 예상 생성 시간 | 예상 재생 시간 |
| --- | --- | --- |
| 100자 | 3.3초 | 15.2초 |
| 200자 | 6.6초 | 30.5초 |
| 500자 | 16.4초 | 76.2초 |
| 1,000자 | 32.8초 | 152.3초 |

전체 생성 후 제공 대비 최초 파일 생성 대기 시간은 약 32.8초 → 6.6초, 약 80% 감소할 것으로 예상한다. 이는 실제 측정값이 아니며 전송, 저장, 큐 대기, LLM 요약, OpenVoice 비용을 제외한 가정이다. 총 생성 시간이 80% 감소한다는 의미도 아니다.

처리 구조:

``` text
LLM 요약 → 문장 단위 분할 → 순차 음성 생성 → 파일별 전달
                              ↓
                    클라이언트 순차 재생
```

-   파일별 sequence 번호로 순서를 보장한다.
-   첫 파일 준비 시 PLAYABLE, 전체 생성 성공 시 COMPLETED, 복구 불가 시 FAILED 등 상태를 구분한다(설계 후보).
-   생성 실패 시 해당 파일 재시도 및 재생 버퍼링을 고려하며, 누락된 파일을 임의로 건너뛰지 않는다.
-   RTF가 충분히 낮다면 병렬 추론 없이도 재생과 생성을 중첩할 수 있다. 병렬화는 CPU 경합과 동시 사용자 처리량을 검증한 뒤 결정한다.

## 8. Follow-up Verification

-   [x] 한국어 TTS 생성 및 ARM64 Docker 확인
-   [x] 모델 캐시 보존 및 완전 오프라인 실행
-   [x] Cold/Warm 성능 기준 확보
-   [x] 한국어 442자·993자 장문 오프라인 각 1회 측정 (RTF 0.239·0.245)
-   [ ] CPU intra-op 1/2/4/8/12 비교 (inter-op 1 고정, 설정별 별도 프로세스)
-   [ ] 100/200/500/1000자 장문 테스트 (실제 업무 문장 사용)
-   [ ] 설정별 워밍업 후 최소 10회 반복, 평균·중앙값·P95·RTF 기록 (P95 안정화에는 더 많은 표본 권장)
-   [ ] 동시 요청별 처리량, 큐 대기, 지연, CPU 및 peak memory 측정
-   [ ] 영어 모델 확보 및 오프라인 검증 (필요 시)
-   [ ] OpenVoice 결합 후 음성 복제 비용 및 품질 측정
-   [ ] 전체 생성 vs 분할 생성의 최초 재생 가능 시간, 총 생성 시간, 재생 중단 횟수 비교
-   [ ] 고객사 배포 환경에서 동일 검증 재현

## 9. Conclusion

MeloTTS는 이번 ARM64 Docker CPU 환경에서 외부 네트워크 없이 한국어 음성을 생성했다. 초기 38\~276초의 지연은 다운로드가 통제되지 않은 측정이었으며, BERT 가중치 확보 및 모델 상주 이후 89자 입력의 Warm 평균 생성 시간은 2.923초, RTF는 약 0.216이었다. 이 결과는 향후 음성 복제 및 증분 처리 설계의 Baseline으로 활용한다.

추가 한국어 장문 테스트에서도 442자·993자 입력의 RTF는 각각 0.239·0.245로 실시간보다 빠른 생성을 확인했다. 단, 소수 입력과 실행에 대한 기술 검증이므로 운영 SLA, 동시 처리량, 장문 성능의 일반화, 음성 품질 및 분할 Pipeline 개선율은 아직 확정할 수 없다.

