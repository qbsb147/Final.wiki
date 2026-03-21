## ⚡ Chat 메시지 읽음 처리 이벤트
### 📌 목적
메시지 조회 시 읽음 처리 작업을 비동기로 분리하여 **빠른 응답 시간(Latency)** 제공

### 🔹 메시지 조회 시 이벤트 발행
```java
@Override
public Page<MessageDto.Response> getMessages(Long roomNo, Pageable pageable) {
    ChatRoom chatRoom = chatRoomRepository.findById(roomNo)
            .orElseThrow(() -> new NotFoundException("해당 채팅방을 찾을 수가 없습니다."));
    Page<MessageProjection> chatMessages = chatMessageRepository.findMessagesWithUnreadAndMember(roomNo, pageable);

    UUID publicUuid = jwtTokenProvider.getPublicUuidFromToken();

     // redis를 통한 서비스 구현
👉  chatEventProducer.sendReadEvent(roomNo, publicUuid);

    return MessageDto.Response(chatMessage);
}
```
* chatEventProducer.sendReadEvent() 메서드를 호출

### 🏗️ 이벤트 리스너 구현
```java
@Service
@RequiredArgsConstructor
public class ChatEventProducer {

    private final RedisTemplate<String, String> redisTemplate;

    public void sendReadEvent(Long roomNo, String publicUuid) {
        // Redis Stream에 저장할 데이터
        Map<String, String> data = Map.of(
            "roomNo", roomNo.toString(),
            "publicUuid", publicUuid
        );

        // chat_read_stream에 메시지 추가
        redisTemplate.opsForStream().add("chat_read_stream", data);
    }
}
```
- Redis Stream은 **String 객체만 저장** 가능  
- 따라서 이벤트 데이터를 `Map<String, String>` 형태로 변환 후 전달
- Stream은 큐처럼 순서대로 메시지를 저장
    * 메시지가 XADD 명령으로 Stream에 추가되면, 내부적으로 항목(Item) 단위로 순서대로 저장
    * 항목(Item) 단위로 ID + Field-Value 쌍으로 저장
    * XREAD 또는 XREADGROUP으로 순서대로 읽을 수 있음
* 일반 큐와 달리 소비 후에도 기록이 남아 재처리 가능
* Consumer Group을 사용하면 여러 소비자가 동시에 읽으면서 안정적 재처리 가능
* 따라서 이벤트 기반 처리, 재시도, 지연 처리 등에 적합

```java

    private final RedisTemplate<String, String> redisTemplate;
    private final MessageReadStatusRepository messageReadStatusRepository;

    @Scheduled(fixedDelay = 1000)
    public void consume() {
        List<MapRecord<String, Object, Object>> messages =
                redisTemplate.opsForStream().read(
                        Consumer.from("group1", "consumer1"),
                        StreamReadOptions.empty().count(10),
                        StreamOffset.fromStart("chat_read_stream"));

        for (MapRecord<String, Object, Object> msg : messages) {
            try {
                Long roomNo = Long.valueOf((String) msg.getValue().get("roomNo"));
                String publicUuidStr = (String) msg.getValue().get("publicUuid");
                UUID publicUuid = UUID.fromString(publicUuidStr);

                // 처리
                messageReadStatusRepository.markMessageRead(roomNo, publicUuid, );

                // ACK
                redisTemplate.opsForStream().acknowledge("chat_read_stream", "group1", msg.getId());
            } catch (Exception e) {
                // 실패 로그 기록 후 재시도 가능
            }
        }
    }
```
## 🔹 설명
* **Consumer Group 사용**
    * `group1` : 그룹 이름
    * `consumer1` : 해당 그룹 내 소비자 이름
    * 여러 소비자가 동시에 Stream을 읽고 처리 가능

* `MapRecord<String, Object, Object>`

| 타입              | 의미                                                               |
| --------------- | ---------------------------------------------------------------- |
| `String`        | Stream의 key, 즉 Stream 이름(`chat_read_stream`)                     |
| `Object` (첫 번째) | 항목의 **Field 이름** (`roomNo`, `publicUuid` 등)                      |
| `Object` (두 번째) | 항목의 **Value** (`"123"` 같은 String 값, Redis Stream은 String만 저장 가능) |

* **메시지 읽기**
    * `StreamReadOptions.empty().count(10)` : 최대 10개씩 읽기
    * `StreamOffset.fromStart("chat_read_stream")` : Stream 처음부터 읽기
* **데이터 변환**
    * Redis Stream은 String 객체만 저장 → Map에서 읽어 Long, UUID로 변환
* **읽음 처리**
    * messageReadStatusRepository.markMessageRead() 호출
* **ACK**
    * redisTemplate.opsForStream().acknowledge()로 처리 완료 표시 → 재시도 방지
* **재시도**
    * 예외 발생 시 로그 기록, 다음 스케줄에서 다시 처리 가능
### ⚙️ 특징
* 주기적으로 Stream을 읽는 Pull 방식 소비자
* Redis Stream + Consumer Group으로 안정적 재처리 가능
* 메시지 처리 실패 시 다시 읽어서 재처리 가능, 중복 처리 방지 위해 ACK 필요