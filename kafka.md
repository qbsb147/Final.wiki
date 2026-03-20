## 📡 Kafka 설치 및 실행
### 1. Kafka 다운로드
👉 [Kafka.apache 다운로드 경로](https://kafka.apache.org/community/downloads/)
Archived Releases → 4.1.1 선택
Binary download 다운로드
💡 Docker가 아닌 로컬 환경 실행 기준이기 때문에 Binary 사용

### 📁 2. 압축 해제
원하는 경로에 압축 해제
(예: C:\kafka)

### ⚙️ 3. KRaft 초기화 (필수)

Kafka 4.x에서는 메타데이터 저장을 위해
👉 클러스터 ID 생성 + 로그 디렉토리 초기화 필요
```bash
bin\windows\kafka-storage.bat random-uuid
```
👉 출력된 UUID 복사 후
```bash
bin\windows\kafka-storage.bat format -t <클러스터ID> -c config\kraft\server.properties
```

### 🚀 4. Kafka 서버 실행
```bash
bin\windows\kafka-server-start.bat config\kraft\server.properties
```

### ✅ 5. 정상 실행 확인

- 에러 없이 실행되면 정상
- 기본 포트: 9092

(로그 출력으로 확인하는 방식이 일반적 → 별도 명령 검증은 환경마다 달라 확실하지 않음)

### 📨 6. 테스트 (토픽 생성 & 메시지 확인)
📌 토픽 생성
```bash
bin\windows\kafka-topics.bat --create --topic test-topic --bootstrap-server localhost:9092 --partitions 1 --replication-factor 1
```
📌 Producer 실행
```bash
bin\windows\kafka-console-producer.bat --topic test-topic --bootstrap-server localhost:9092
```
📌 Consumer 실행
```bash
bin\windows\kafka-console-consumer.bat --topic test-topic --from-beginning --bootstrap-server localhost:9092
```
👉 메시지 입력 → Consumer에 출력되면 정상 🎉

👉 Kafka 4.x부터는 Zookeeper 없이 KRaft 단독 실행 구조