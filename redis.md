## 🧠 Redis 설치 및 적용법
### 1. Redis 설치
👉 https://github.com/microsoftarchive/redis/releases
위 경로에서
Redis-x64-3.0.504.msi 다운로드 후 설치 (➡️ 다음 계속 클릭)

### 🖥️ 2. Redis 실행
경로: `C:\Program Files\Redis`
`redis-cli` 실행

### ✅ 3. 정상 동작 확인
```bash
ping
```
👉 응답:
`PONG`
➡️ 정상 설치 완료 🎉

### 📚 4. Gradle 의존성 추가
```gradle
// redis
implementation 'org.springframework.boot:spring-boot-starter-data-redis'
```

### ⚙️ 5. application.yml 설정
```yaml
spring:
  data:
    redis:
      host: localhost
      port: 6379
```

### 🔍 한 줄 정리
👉 Redis 실행 후 `PONG` 확인 + Spring Redis 의존성 및 설정 추가하면 끝