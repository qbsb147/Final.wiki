## 📡 Kafka 설치 및 실행
## 1. Kafka 다운로드
👉 https://kafka.apache.org/community/downloads/
Archived Releases → 4.1.1 선택
Binary download 다운로드
💡 Docker가 아닌 로컬 환경 실행 기준이기 때문에 Binary 사용

## 📁 2. 압축 해제
원하는 경로에 압축 해제
(예: C:\kafka)

## ⚙️ 3. KRaft 초기화 (필수)

Kafka 4.x에서는 메타데이터 저장을 위해
👉 클러스터 ID 생성 + 로그 디렉토리 초기화 필요
```bash
bin\windows\kafka-storage.bat random-uuid
```
👉 출력된 UUID 복사 후
```bash
bin\windows\kafka-storage.bat format -t <클러스터ID> -c config\kraft\server.properties
