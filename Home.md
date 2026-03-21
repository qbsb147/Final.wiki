## 📌 프로젝트 개요
본 프로젝트는 실시간 채팅 시스템을 기반으로  
이벤트 기반 아키텍처(Event-Driven Architecture, EDA)를 적용하여  
확장성과 성능을 개선하는 것을 목표로 합니다.

기존의 동기 처리 구조에서 발생하는 병목을 해결하기 위해  
WebSocket, Redis, Kafka, Debezium을 활용하여  
비동기 이벤트 스트리밍 구조로 발전시켰습니다.

---

## 🚀 핵심 목표
- WebSocket 기반 실시간 통신 구현
- Redis Pub/Sub을 활용한 이벤트 브로드캐스트
- Kafka를 통한 비동기 이벤트 스트리밍 처리
- Debezium CDC를 통한 데이터 변경 이벤트 추적
- 서비스 간 결합도를 낮춘 이벤트 기반 구조 설계