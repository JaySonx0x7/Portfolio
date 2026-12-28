---
title: Son Jong-geon Resume
author: Son Jong-geon
geometry: margin=2cm
fontsize: 10pt
mainfont: "Arial"
---

# Son Jong-geon (손종건)

Backend / Full-Stack Engineer — 7 years of experience
jgson0711@gmail.com | +82-10-9020-6657 | Based in Siheung, South Korea
GitHub: [JaySonx0x7](https://github.com/JaySonx0x7) | Portfolio: [JaySonx0x7/Portfolio](https://github.com/JaySonx0x7/Portfolio)

---

## Summary

Full-stack engineer with 7 years of experience, currently focused on industrial robotics control platforms built on the .NET / Unity stack. Started my career in Unity-based VR/AR and 3D content development, and now lead backend and frontend development for AMR fleet management systems. Strong track record in integrating heterogeneous hardware through industrial protocols such as VDA5050, ROS2, MQTT, CAN, UDP, and WebRTC. Designed and maintain 17 in-house shared libraries used across all company projects, improving organization-wide development productivity. Experienced in AI-native development workflows leveraging Claude Code, Antigravity, and Gemini for faster design, implementation, and refactoring cycles.

---

## Core Skills

- **Languages**: C#, TypeScript
- **Backend**: .NET 10, ASP.NET Core, EF Core, Dapper, Clean Architecture, CQRS, DDD
- **Frontend**: Unity 6, WPF (Prism / DryIoc), React, Blazor WebAssembly
- **Databases**: PostgreSQL, Redis, Oracle, MS-SQL
- **Protocols**: VDA5050, ROS2, MQTT, CAN, UDP, WebRTC, gRPC, SignalR
- **Architecture**: Clean Architecture, CQRS, DDD, MVVM, Microservice-oriented design
- **DevOps / Infra**: Docker, Jenkins, GitHub Actions, Linux, Velopack, Windows Service
- **Testing**: xUnit, NSubstitute, Shouldly, Testcontainers
- **Observability**: Serilog, OpenTelemetry, Lichtblick
- **AI Collaboration**: Claude Code, Antigravity, Gemini

---

## Experience

### ZenixRobotics Inc. — Advanced Technology Center, Dev Team 1, Assistant Manager
Apr 2025 — Present

Leading full-stack development of an industrial AMR (Autonomous Mobile Robot) fleet management platform. Designed the system on .NET 10 and ASP.NET Core using Clean Architecture, CQRS, and DDD, with services separated along domain boundaries.

**SW_ACS-Backend** — AMR fleet management backend
Stack: .NET 10, ASP.NET Core, CQRS, VDA5050, MQTT, Polly
- Designed a 4-layer Clean Architecture (Domain, Application, Infrastructure, Host).
- Implemented a custom CQRS Mediator in response to the MediatR commercial-license change, eliminating annual licensing cost for the company.
- Integrated heterogeneous-vendor AMRs through a single control interface based on the VDA5050 standard protocol.
- Built real-time state reception and command dispatch for dozens of robots over MQTT.
- Applied Polly-based resilience patterns (retry, circuit breaker, timeout) and deployed as a Windows Service for 24/7 industrial operation.

**SW_VMS** — AGV vehicle management WPF application
Stack: WPF, Prism (DryIoc), LiveCharts2, CAN, UDP, NVL, gRPC, Velopack
- Designed MVVM + Region architecture based on Prism (DryIoc).
- Implemented 8 screens: Home, Dashboard, Monitoring, Analysis, Transmission, Log, Inventory, Setting.
- Received and visualized real-time data from CAN, UDP, and NVL channels using LiveCharts2.
- Built a Velopack-based auto-update pipeline that eliminated the need for manual on-site deployments.

**In-house shared library suite (17 packages)**
Stack: .NET, NuGet, xUnit, NSubstitute, Shouldly, Testcontainers
- Designed and maintained 17 shared libraries, including Fleet, VDA5050, ROS2, MQTT, CAN, UDP, MCAP, Mediator, Database, Log, User, Variable, NVL, File, LiveCharts2, and WPF.
- Significantly reduced duplicated code across projects and shortened new-project setup time.
- Built unit tests and CI pipelines for each library.

**Other projects** — SW_NMS (ROS2 + Foxglove Bridge on Linux), SW_ACS-Frontend (Unity 6 digital twin), SW_FMS_Mock, SW_BMS, WebRTCServer.


### Virnect Inc. — Unity Team, Team Member
Oct 2023 — Apr 2025 (1 year 7 months)

Led end-to-end Unity-based VR/AR and 3D content development, from planning and implementation to on-site installation. Supported multiple platforms including Meta Quest 2 / 3 / Pro, HoloLens 2, and Mobile.

- **KISTI Work Bench (2nd and 3rd year)** — VR/AR authoring and collaboration platform. Used Photon, MRTK3, USDA, and UI Toolkit.
- **Defense Industry Expo urban-combat content** — Spatial alignment via Oculus MRUK, Unity AI Navigation on HoloLens 2.
- **Korea Railroad Research Institute (3rd year)** — Subway fire-response training AR. Spatial alignment via Azure Spatial Anchor, MRTK2. Demonstrated at Daejeon Sinheung Station.


### IsPark Inc. — VR/AR Team, Assistant Manager
Aug 2020 — Oct 2023 (3 years 3 months)

Delivered 11+ Unity-based VR/AR projects across industrial and public sectors. Supported a wide range of devices including Samsung HMD Odyssey, Vive, Oculus, HoloLens, NReal, and Mobile.

- **iVerse integrated platform** (Feb 2023 — May 2023) — Metaverse platform integrating Plant, Shop, Science, and Defence content. Oculus Spatial Anchor, Photon networking.
- **Busan Port Authority smart logistics platform** (Aug 2022 — Jan 2023) — Digital twin for yard, vessel, and yard-truck monitoring. Oracle DB integration and query optimization.
- **VR remote education training simulator** (Jul 2021 — Jul 2022) — VR interaction (gaze, gesture, controller, drag, teleport), scene transitions, VR/AR switching.
- **Digital Pavilion showroom** (Jan 2022 — Feb 2022) — Immersive HoloLens 2 content. Volumetric data control, PC to HoloLens 2 UDP synchronization.
- **VR/AR unmanned-vessel experience system** (Oct 2021 — Dec 2021) — Simulator / Kiosk / HMD communication over UDP. Boat rolling, pitching, yawing simulation.
- **AR process system (Taelim)** (Jun 2021 — Sep 2021) — AR Foundation, Vuforia, OpenCV, Azure Spatial Anchor on HoloLens 2 UWP.
- Other: 2020 XR Grand Challenge (4th place), Digital-twin 3D Viewer, and more.

---

## Education

**Hanshin University** — B.S. in Computer Science (2014 — 2021)

## Awards and Certifications

- Silver Prize, Hanshin University Software Contest (Feb 2017)
- Driver's License (Class 1, Oct 2016)

## Languages

- Korean (Native)
- English (Conversational, comfortable reading technical specifications and documentation)
