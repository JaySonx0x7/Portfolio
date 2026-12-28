# SW_ACS-Backend
진행 기간: 2026/11/11 ~ 재직중
Tool: Visual Studio, Rider, Git, Docker
Platform: Window, Linux
Pipeline: -
Skill: C#, .NET 10, ASP.NET Core, Clean Architecture, CQRS, DDD, VDA5050, MQTT, Polly, Custom Mediator
Hadrware: Industrial PC, AMR
관련 활동: 산업 현장 가동

# 요약
- **AMR 로봇 플릿을 실시간으로 관제·배차·모니터링하는 산업용 백엔드 서버**
1. 이기종 벤더 AMR을 VDA5050 표준으로 통합 제어
2. MQTT 기반 실시간 상태 수신 및 명령 발행
3. 로봇 플릿 배차 · 경로 · 작업 관리
4. Unity Frontend(SW_ACS-Frontend)와 연동

# 수행 내용
- Clean Architecture 기반 4계층 (Domain · Application · Infrastructure · Host) 구조 설계
- Custom Mediator 자체 구현 — MediatR 유료화 대응, 연간 라이선스 비용 절감
- VDA5050 표준 프로토콜 기반 이기종 벤더 AMR 단일 인터페이스 통합 제어
- MQTT 기반 수십 대 로봇 실시간 상태 수신 및 명령 발행
- Polly 기반 Resilience (재시도 · 서킷브레이커 · 타임아웃) 적용
- Windows Service 호스팅 구성 (산업 현장 상시 구동)
- Unity Frontend(SW_ACS-Frontend) 연동용 API 설계

# 결과물
- [Simulator](https://youtu.be/ftCpe7mQqSc)