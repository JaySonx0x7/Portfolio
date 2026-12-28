# SW_VMS
진행 기간: 2025/11/28 ~ 2026/04/17
유지보수 및 수정사항 반영: ~ 재직중
Tool: Visual Studio, Rider, Git
Platform: Window
Pipeline: -
Skill: C#, WPF, Prism (DryIoc), MVVM, LiveCharts2, CAN, UDP, NVL, gRPC, Protobuf, Velopack, Serilog
Hadrware: Window, AGV (PAGV)
관련 활동: 현장 배포 · 상시 모니터링

# 요약
- **AGV의 통신 상태·변수 데이터·운전 이력을 실시간 모니터링·관리하는 WPF 애플리케이션**
1. 실시간 상태 모니터링 (속도·회전·센서·비상정지)
2. 변수 데이터 실시간 그래프 및 기록(REC)
3. 저장된 기록 파일 분석
4. NVL 변수 전송 관리 (관리자 전용)
5. 사용자 권한 분리 (일반 / 관리자)

# 수행 내용
- Prism(DryIoc) 기반 MVVM + Region 구조 설계
- Home (실시간 상태) / Dashboard (변수 카드) / Monitoring (실시간 그래프 및 REC) / Analysis (기록 파일 분석) / Transmission (NVL 변수 전송) / Log / Inventory / Setting 8개 화면 구현
- CAN · UDP · NVL 통신 설정 및 실시간 데이터 수신
- LiveCharts2 기반 변수 실시간 그래프 렌더링
- 사용자 권한 분리 (일반 / 관리자)
- gRPC + Protobuf 기반 외부 서비스 연동
- Velopack 기반 자동 업데이트 · 배포 파이프라인 구축 — 현장 수동 배포 공수 제거
- Serilog 기반 이벤트 로그 조회 · 내보내기

# 결과물
- [SW_VMS](https://youtu.be/VCtuT4zV728)
- [데이터 취득](https://youtu.be/GRGhx7FYXLI)
- [CAN 통신 테스트](https://youtu.be/Q0t4CkdJcxU)