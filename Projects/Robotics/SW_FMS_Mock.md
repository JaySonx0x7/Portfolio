# SW_FMS_Mock
진행 기간: 2026/06/04 ~ 2026/06/12
Tool: Visual Studio, Rider, Git, Docker, Mosquitto
Platform: Window
Pipeline: -
Skill: C#, .NET 10, VDA5050, MQTT, WPF, Prism, MaterialDesign, MapGraph, Docker Compose
Hadrware: Window
관련 활동: FMS-AGV 통합 테스트 환경 구축

# 요약
- **실제 AGV 하드웨어 없이 FMS-AGV 간 MQTT 통신과 경로 계획을 테스트하기 위한 Mock 시스템**
1. 가상 AGV 생성 및 VDA5050 메시지 송수신
2. MapGraph 기반 경로 계획 엔진
3. Fleet 관리 · Order 발행 · Connection 상태 추적
4. WPF 기반 Fleet 모니터링 UI

# 수행 내용
- AgvSession 기반 AGV 1대당 런타임 컨텍스트 캡슐화 설계
- VDA5050 Order / InstantActions / Connection / State 메시지 처리 구현
- MapGraph (Node + Edge 방향 그래프) 기반 경로 계획 엔진 구현
- Active Order 중복 발행 방지 로직 (AGV당 최대 1 Order)
- ConnectionState (ONLINE/OFFLINE/CONNECTIONBROKEN) 관리
- Docker Compose + Mosquitto MQTT 브로커 환경 구성
- WPF + MaterialDesign 기반 Fleet 모니터링 UI

# 결과물
- [SW_FMS_Mock](https://youtu.be/vwwVv60OnUc)