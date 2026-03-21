## 📡 Kafka & Kafka Connect Wiki Guide
### Kafka 설치 및 스토리지 초기화
```bat
REM UUID 생성
.\bin\windows\kafka-storage.bat random-uuid

REM 스토리지 포맷 초기화 (KRaft 모드)
.\bin\windows\kafka-storage.bat format -t XXXXXXXXXXXXXXXX -c .\config\server.properties