# 제닉스로보틱스(주)

선행기술센터 개발 1팀 · 대리
2025.04 ~ 재직중

---

산업용 자율주행 로봇(AMR) 관제 플랫폼을 백엔드와 Frontend 양쪽에서 개발하고 있습니다.
.NET 10 · ASP.NET Core 기반으로 Clean Architecture, CQRS, DDD를 적용하고,
도메인 경계에 따라 서비스를 분리한 구조로 설계했습니다.
VDA5050, ROS2, MQTT 등 산업용 프로토콜을 통해 이기종 벤더의 로봇과 설비를 통합하고,
NVIDIA Isaac Sim과의 양방향 통신 PoC를 진행하며 시뮬레이션 환경에서 관제 로직을 검증하는 흐름도 다뤘습니다.
Unity · WPF · React 기반으로 현장을 실시간 디지털 트윈으로 시각화하는 Frontend도 함께 다룹니다.
사내 공용 라이브러리 17종을 직접 설계·유지보수하면서 전사 개발 생산성을 끌어올리는 일에도 참여하고 있습니다.

개발 과정에서는 Claude Code, Antigravity, Gemini 등 AI 에이전트를 적극적으로 활용해 반복 작업을 자동화하고,
설계 리뷰나 리팩토링을 빠르게 반복하는 워크플로우에 익숙합니다.

---

## 주요 기술

- Languages — C#
- Backend — .NET 10, ASP.NET Core, Clean Architecture, CQRS, DDD, Custom Mediator, Polly
- Frontend — Unity 6, WPF (Prism / DryIoc), Blazor WebAssembly
- Data — EF Core, Dapper, PostgreSQL, Redis
- Protocols — VDA5050, ROS2, MQTT, CAN, UDP, WebRTC, gRPC, SignalR, SECS/GEM
- DevOps — Docker, Jenkins, GitHub Actions, Velopack
- Testing — xUnit, NSubstitute, Shouldly, Testcontainers
- Observability — Serilog, OpenTelemetry, Lichtblick
- AI 협업 — Claude Code, Antigravity, Gemini

---

## 주요 프로젝트

### Backend

- [SW_ACS-Backend](../Projects/Robotics/SW_ACS-Backend.md) — AMR 로봇 통합 관제 백엔드 · .NET 10, ASP.NET Core, VDA5050, MQTT
- [SW_NMS](../Projects/Robotics/SW_NMS.md) — ROS2 기반 Navigation 관제 서버 (Linux) · ASP.NET Core, ROS2, Foxglove Bridge
- [SW_FMS_Mock](../Projects/Robotics/SW_FMS_Mock.md) — VDA5050 AGV Fleet 시뮬레이터 · VDA5050, MQTT, Docker, WPF
- [WebRTCServer](../Projects/Robotics/WebRTCServer.md) — Blazor WASM WebRTC 영상 중계 · Blazor WASM, SignalR, WebRTC

### Frontend

- [SW_ACS-Frontend](../Projects/Robotics/SW_ACS-Frontend.md) — Unity 디지털 트윈 관제 · Unity 6, UI Toolkit, VContainer, UniTask, R3
- [SW_VMS](../Projects/Robotics/SW_VMS.md) — AGV 차량 관리 WPF · WPF, Prism, LiveCharts2, CAN, UDP, gRPC
- [SW_BMS](../Projects/Robotics/SW_BMS.md) — 배터리 관리 WPF · WPF, MVVM, CAN

### 사내 공용 라이브러리

- [사내 공용 라이브러리 17종](../Projects/Robotics/사내%20공용%20라이브러리.md)
  Fleet · VDA5050 · ROS2 · MQTT · CAN · UDP · MCAP · Mediator · Database · Log · User · Variable · NVL · File · LiveCharts2 · WPF

---

## 성과

- MediatR 유료화에 대응해 Custom Mediator를 자체 구현, 연간 라이선스 비용을 절감했습니다.
- VDA5050 표준 적용으로 이기종 벤더 AMR을 단일 인터페이스에서 통합 제어할 수 있도록 설계했습니다.
- NVIDIA Isaac Sim과 .NET 백엔드 간 양방향 통신 PoC를 진행해 시뮬레이션 기반 관제 검증 환경을 마련했습니다.
- 사내 공용 라이브러리 17종을 전사에 공유해 프로젝트 간 중복 코드를 제거하고, 신규 프로젝트 셋업 시간을 크게 줄였습니다.
- Velopack 기반 자동 업데이트 파이프라인을 구축해 현장 수동 배포 공수를 제거했습니다.
- AI 에이전트 기반 개발 워크플로우를 도입해 설계·구현·리팩토링 주기를 단축했습니다.
