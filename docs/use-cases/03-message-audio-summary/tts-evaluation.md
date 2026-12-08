1. 파이썬 3.10 버전 설치, 가상환경에서 MeloTTS 설치
    # 파이썬 3.10 설치 
    brew install python@3.10

    # 가상환경 생성
    python3.10 -m venv .venv

    # 가상환경 활성화
    source .venv/bin/activate

    # MeloTTS 설치 - 1
    python -m pip install --upgrade pip setuptools wheel
    
    # MeloTTS 설치 - 2
    pip install -e .

    # 추가 리소스 다운로드 
    python -m unidic download

    # 설치 확인 
    python -c "from melo.api import TTS; print('OK')"

1. 파일에 대한 기대 내용
[text](<test-data/001_디버깅 메시지 (로그 포함).txt>) 
    “모바일 접속 문제를 조사한 로그가 공유됐습니다. 로그의 세부 원인과 해결 여부는 확인이 필요합니다.”

[text](<test-data/002_신한금융그룹 전화이력 건수.txt>)
    “김훈 대리가 신한금융그룹 스윙챗 전화이력 건수 조회 API를 안내했습니다. 현재 테스트 데이터는 에이 에이 계정에만 있어, API 응답도 해당 계정 기준입니다.”

[text](<test-data/003_신한금융그룹 태그쪽지.txt>) 
    “김훈 대리가 태그 쪽지 발송과 조회 API 변경 사항을 공유했습니다. 태그와 피드백 정보가 추가됐으며, 피드백 전송은 현재 연결 문제로 오류가 발생합니다.”
    "Assistant Manager Kim Hoon shared the changes regarding the tag-side and lookup APIs."

[text](<test-data/004_오라클 리눅스 정보 전달.txt>)
    “김훈 대리가 신한금융그룹 스윙챗 전화이력 건수 조회 API를 안내했습니다. 현재 테스트 데이터는 에이 에이 계정에만 있어, API 응답도 해당 계정 기준입니다.”
    "キム・フン代理が、新韓金融グループの「スウィングチャット（Swing Chat）」通話履歴件数照会APIについて案内しました。現在、テストデータは「A A」アカウントにのみ存在するため、APIのレスポンスも当該アカウントに基づいたものとなっています。"