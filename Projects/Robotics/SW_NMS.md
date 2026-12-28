# SW_NMS
진행 기간: 2026/04/23 ~ 2026/11/13
Tool: Visual Studio, Rider, Git, Docker
Platform: Linux
Pipeline: -
Skill: C#, ASP.NET Core, ROS2, Foxglove Bridge, Carter, Scalar OpenAPI, MCAP, Serilog, Lichtblick
Hadrware: SLAM PC (Linux), Industrial PC
관련 활동: 산업 현장 가동

# 요약
- **SLAM PC와 Foxglove UI를 중계하는 ROS2 기반 로봇 Navigation 통합 관리 서버**
1. SLAM PC(ROS2 Humble) ↔ Foxglove UI 중계
2. 로봇 Localization · Calibration · Power 제어 명령 수신·전달
3. ROS2 토픽 데이터 스트리밍 어댑터
4. 로봇 Bag 로그 시각화

# 수행 내용
- ROS2 Humble + Foxglove Bridge (foxglove.sdk.v1) 연동
- WebSocket Middleware를 통한 Foxglove UI(foxglove.websocket.v1) 서버 구현
- Control Command 수신 및 ROS2 전달 흐름 구축 (/control/localization, /control/calibration, /control/power)
- StreamAdapter 구조 설계 (CDR Binary ↔ JSON 변환)
- MockBridge 개발 (전 토픽 시뮬레이션용 Foxglove sdk 서버)
- Carter 기반 Minimal API 모듈화 · Scalar OpenAPI 문서화
- Serilog + Rolling File Sink 로깅
- Lichtblick 기반 ROS2 Bag 시각화 연동
- Linux 타겟 빌드 및 배포 환경 구성

# 결과물
- [SW_NMS](https://youtu.be/_-VwdVgOjeY)
- [부가 기능](https://youtu.be/ueqF29N8o5o)
- [항만 주행](https://youtu.be/GQU6I5LFYco)