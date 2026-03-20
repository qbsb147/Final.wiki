## 📡 Debezium + MySQL 설정 가이드 (Standalone 기준)
💡 실습 환경: 단일 서버에서 Kafka Connect Standalone 모드로 Debezium MySQL Connector 실행

### 1️⃣ MySQL 서버 설정
Debezium이 MySQL의 변경 데이터를 읽으려면 다음 옵션이 필요합니다.  
Windows: my.ini / Linux: my.cnf  
```INI
# Binlog 활성화
log_bin=mysql-bin

# GTID 활성화
gtid_mode=ON
enforce_gtid_consistency=ON


### 1️⃣ Kafka Connect Standalone 설정
파일: `config/connect-standalone.properties`
```properties
plugin.path=C:/kafka_2.13-4.1.1/plugins
```
- Debezium Connector가 위치한 폴더를 지정
- Standalone 모드에서 Connector 자동 로드

### 2️⃣ Debezium Connector 설정 (Properties 파일)
파일: `config/connect-mysql-source.properties`
```properties
name=example_connector
connector.class=io.debezium.connector.mysql.MySqlConnector
connection.url=jdbc:mysql://localhost:3306/example_db?serverTimezone=Asia/Seoul&useUnicode=true&characterEncoding=UTF-8

# DB 연결
database.hostname=localhost
database.port=3306
database.user=example_user
database.password=password

# Server ID / Prefix
database.server.id=12345
database.server.name=example_server

# History Topic
database.history.kafka.bootstrap.servers=localhost:9092
database.history.kafka.topic=example_schema_history

# 감시할 테이블
database.include.list=example_db
table.include.list=example_table

# Kafka 토픽 prefix
topic.prefix=example_topic

# 옵션
include.schema.changes=true
database.serverTimezone=Asia/Seoul
```
💡 모든 이름과 비밀번호를 예시용 안전한 값으로 변경

### 3️⃣ Kafka Connect 실행 (Standalone)
```bash
bin\windows\connect-standalone.bat config\connect-standalone.properties config\connect-mysql-source.properties
```
- Standalone 모드에서 properties 파일을 바로 읽어 실행
- 설치 단계에서 배치한 Debezium Connector와 MySQL JDBC를 자동 로드

### 🔹 동작 흐름
`MySQL → Debezium → Kafka → Consumer`
⚠️ 포인트
- Standalone 모드: 단일 서버/단일 프로세스 실행
- plugin.path 필수 설정
- JSON 파일은 REST API용으로 Standalone 환경에서는 필요 없음
- Properties 파일 하나로 Connector 구성 및 실행 가능