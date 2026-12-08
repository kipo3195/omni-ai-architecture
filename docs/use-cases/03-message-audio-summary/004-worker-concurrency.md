## Worker Concurrency Benchmark

### 1. 검증 목적

제한된 CPU 자원 환경에서 TTS Worker의 동시 실행 수에 따른 전체 요청 처리량, 개별 요청의 생성 시간 및 시스템 자원 소비량을 측정한다.

이를 통해 Worker 확장에 따른 Latency와 Throughput 간의 Trade-off를 확인하고, 운영 환경의 Worker Pool 크기 및 최대 동시 실행 정책을 수립하기 위한 근거를 확보한다.

### 2. 검증 조건

| 항목 | 설정 |
|---|---|
| Model | MeloTTS KR |
| Architecture | linux/arm64 |
| CPU Limit | 8 |
| 가용 메모리 | 7.75GiB |
| Worker | 1, 2, 3 |
| Worker당 Intra-op Threads | 4 |
| Worker당 Inter-op Threads | 1 |
| Worker당 Model Instance | 1 |
| Worker 실행 방식 | 독립 Python Process |
| Network | Offline |
| 전체 측정 요청 | 케이스별 30건 |
| Warm-up | Worker별 1회 |

### 3. Measurement

| 지표 | 1 Worker | 2 Workers | 3 Workers |
|---|---:|---:|---:|
| Total Elapsed (s) | 91.157 | 77.989 | 79.505 |
| Throughput (RPM) | 19.75 | 23.08 | 22.64 |
| Avg Latency (ms) | 3038.22 | 5174.03 | 7833.59 |
| P95 Latency (ms) | 3922.18 | 5636.34 | 8640.85 |
| CPU Time (ms) | 18402.34 | 19929.92 | 20927.40 |
| CPU Utilization (%) | 605.62 | 766.65 | 789.67 |
| Container Peak Memory (MiB) | 2790.95 | 4899.33 | 6713.04 |
| Avg RTF | 0.2235 | 0.3814 | 0.5778 |
| Max RTF | 0.2903 | 0.4376 | 0.7048 |
| Throughput Increase (%) | 0.00 | 16.89 | 14.65 |
| Latency Increase (%) | 0.00 | 70.30 | 157.83 |
| Scaling Efficiency (%) | 100.00 | 58.45 | 38.22 |

### 4. Conclusion

컨테이너의 CPU 자원 할당량을 8개 분량으로 제한하고, Worker당 Intra-op Thread 수를 4개로 고정한 상태에서 Worker 수를 1, 2, 3개로 변경하여 동시 실행 성능을 측정하였다.

Worker 2개 환경에서 분당 23.08건의 요청을 처리하여 단일 Worker 대비 16.89%의 Throughput 증가를 확인하였다. 전체 30건의 요청 처리 시간은 91.157초에서 77.989초로 약 14.45% 감소하였다. 다만 개별 요청의 평균 생성 시간은 70.30% 증가하여 Latency와 Throughput 간의 Trade-off가 존재함을 확인하였다.

Worker 3개 환경에서는 Worker 2개 대비 처리량이 약 1.91% 감소하였으며, 개별 요청의 평균 생성 시간은 51.40%, 최대 메모리 사용량은 37.02% 증가하였다.

또한 Worker 2개 및 3개 환경에서 할당된 CPU 자원 대비 음성 생성 CPU 사용률이 각각 95.83%, 98.71%로 측정되었다. 이를 통해 제한된 CPU 자원 환경에서 Worker의 지속적인 확장이 처리량 증가를 보장하지 않으며, 개별 요청의 처리 지연 및 자원 소비량 증가로 이어질 수 있음을 확인하였다.

모든 검증 케이스에서 최대 RTF는 1 미만으로 측정되었으며, Worker 2개 환경에서도 평균 RTF 0.3814, 최대 RTF 0.4376을 기록하여 측정된 모든 요청에서 음성 재생 시간보다 빠른 생성이 가능하였다.

따라서 현재 검증 환경에서는 Worker 2개를 처리량 중심의 운영 정책 후보로 선정하였다. 개별 요청의 응답 시간이 중요한 경우에는 단일 Worker를 사용하는 방식도 고려할 수 있다.

운영 환경에서는 제한된 CPU 및 메모리 자원을 효율적으로 활용하기 위해 Worker Pool의 크기를 제한하고, 최대 동시 실행 수를 초과하는 요청에 대해서는 작업 큐 및 Backpressure 정책을 적용하는 방향을 검토한다.

### 5. Limitations

- 동일한 입력 데이터와 고정된 전체 요청 수를 기준으로 측정하였다.
- Worker별 독립적인 모델 인스턴스를 사용하였다.
- 요청 유입 속도 및 Queue Waiting Time은 측정 범위에 포함하지 않았다.
- CPU 경합 및 연산 비용 증가의 구체적인 원인은 프로파일링하지 않았다.
- 케이스별 전체 벤치마크를 반복 수행하지 않았으므로 처리량 차이의 통계적 유의성은 확인하지 않았다.
- 실제 운영 환경의 다른 기능과의 자원 경합은 별도 검증이 필요하다.