![Hi! I'm DongHyun Cho](https://capsule-render.vercel.app/api?type=waving&color=55F5F8&height=190&section=header&text=Hi%21%20I%27m%20DongHyun%20Cho&fontSize=42&fontColor=FFFFFF)

## 👋 About Me

백엔드 개발과 데이터베이스 설계를 공부하는 소프트웨어 전공 학부생입니다.

| 구분 | 내용 |
| :--- | :--- |
| 주 관심 분야 | ![Backend](https://img.shields.io/badge/Backend-1D4ED8?style=flat-square) ![Database Design](https://img.shields.io/badge/Database%20Design-1D4ED8?style=flat-square) |
| 더 공부하고 싶은 분야 | ![Data Engineering](https://img.shields.io/badge/Data%20Engineering-475569?style=flat-square) ![Public Data](https://img.shields.io/badge/Public%20Data-475569?style=flat-square) ![GIS](https://img.shields.io/badge/GIS-475569?style=flat-square) |

## 📁 Projects

| 프로젝트 | 내용 | 상태 |
| :--- | :--- | :--- |
| [**AI 기반 지능형 침수 감지 및 도로 안전 관리 시스템**](#ai-기반-지능형-침수-감지-및-도로-안전-관리-시스템) | 카메라로 지하차도·터널의 침수 위험을 감지하고 경보, 관제, 대응 기록으로 연결하는 팀 캡스톤 | ![Completed](https://img.shields.io/badge/Completed-166534?style=flat-square) |
| [**NotiFilter**](https://github.com/jo-d-h/NotiFilter) | 안드로이드 사용자를 위한 개인 맞춤형 온디바이스 알림 필터 | ![Early Development](https://img.shields.io/badge/Early%20Development-1D4ED8?style=flat-square) |
| [**부산의 밤, 빛으로 잇다**](https://github.com/jo-d-h/Busan-Drone-Show) | 부산의 바다와 도시를 6개 장면으로 표현한 2,500대 규모의 3D 드론쇼 시뮬레이션 | ![Completed](https://img.shields.io/badge/Completed-166534?style=flat-square) |

### AI 기반 지능형 침수 감지 및 도로 안전 관리 시스템

라즈베리파이 카메라가 약 3초마다 보낸 사진을 YOLO와 OpenCV로 분석해 침수를 **정상·주의·경고·위험**으로 분류하는 4인 팀 캡스톤입니다. Spring Boot와 MySQL이 확정 단계와 대응 이력을 기록하고, React 관제 화면에서 실시간 영상·경보를 확인합니다. 운영 데이터는 Ollama를 이용한 일일 보고서에도 사용됩니다.

| 대회 및 활동 | 결과 |
| :--- | :--- |
| 교내 콜라보 프로젝트 경진대회 | **최우수상(1등)** |
| 2차 모두의 창업 | **1라운드 참가** |
| 캡스톤디자인 경진대회 | **2026년 12월 9일 참가 예정** |

#### 맡은 역할 · 백엔드, DB, Azure 운영

- **위험 단계 확정** · 물결이나 반사로 한 장의 사진에서 오판이 발생할 수 있어 같은 후보 단계가 상향 4장, 하향 5장 연속 들어올 때만 확정하도록 구현했습니다. 오래된 사진과 중복 촬영 시각, 분석 실패 결과는 확정 횟수에서 제외하고 사진이 끊기면 기존 단계를 유지한 채 확인이 필요하다고 표시했습니다.
- **경보와 이메일** · 확정 단계가 바뀌면 경보를 갱신하고 시설 배정과 역할에 따라 이메일을 발송하도록 구현했습니다. 동일 알림은 30분 동안 중복을 억제하고, 발송 성공·실패·억제 결과를 DB에 남겼습니다. 관리자가 경보를 확인하거나 차단 대응을 기록할 수 있도록 API를 연결했습니다.
- **DB와 API** · 시설·장치, AI 판정, 위험도, 경보·조치, 알림 이력을 MySQL로 설계하고 Spring Boot 수신·조회 API를 구현했습니다. 로그인한 사용자는 배정된 시설의 데이터와 영상을 조회하도록 권한을 적용했습니다. 팀이 같은 환경에서 작업할 수 있도록 ERD, 마이그레이션 적용 절차와 API 요청 예시도 정리했습니다.
- **현장 장치와 Azure** · 노트북을 거치던 구조를 라즈베리파이가 Azure에 직접 사진을 올리고 영상과 관리 연결을 유지하는 구조로 전환했습니다. 전송 서비스 자동 재시작과 네트워크 자동 전환을 구성하고, Wi-Fi 단절과 파이 재부팅 뒤 복구를 확인했습니다. 시연용 수조 제작, 카메라 설치와 학습 사진 촬영은 팀원들과 함께 진행했습니다.

**팀 시연 결과** · 수조에서 수위를 올리며 주의 → 경고 → 위험 단계가 차례로 확정되고, 단계별 이메일이 수신되며, 관제 화면에 같은 단계가 표시되는 것을 확인했습니다. 실제 지하차도의 카메라 환경에서 반복 검증하는 것은 후속 과제입니다.

### 🔔 NotiFilter

중요한 알림을 놓치지 않도록, 사용자 기준에 따라 Android 알림을 분류하는 개인 프로젝트입니다. 초기 버전에서는 실기기에서 수신 알림 데이터를 확인하고 기본 필터링을 검증하는 것을 목표로 합니다. 사용자의 선호를 반영하는 AI 개인화는 이후 확장 기능으로 구상하고 있습니다.

![Android](https://img.shields.io/badge/Android-166534?style=flat-square&logo=android&logoColor=white)

### 부산의 밤, 빛으로 잇다 · 3D 드론쇼 시뮬레이션

C++과 OpenGL로 2,500대의 가상 드론을 움직여 부산의 바다와 도시를 6개 장면으로 표현한 비주얼컴퓨팅 수업의 3인 팀 프로젝트입니다.

- **팀장 · 스토리텔링과 통합** · 6개 장면의 순서와 전환을 설계하고, 팀원들이 만든 대형·이동·배경·조명 코드를 하나의 시뮬레이션으로 통합했습니다.
- **타임라인과 조명** · ShowPlan에 장면별 이동·유지·순차 점등 시각을 구현했습니다. 속도와 가속도 상한을 적용한 뒤 전체 시간표를 조정해 약 147초의 시뮬레이션을 1.6배속으로 재생하는 약 92초 시연을 완성했습니다. 장면별 블룸 강도와 광안대교 케이블 LED 연출도 추가했습니다.
- **검증과 발표** · 최종 통합본의 이동 8,829개 구간에서 최소 간격 2m 위반이 0건임을 확인하고, 제안서·중간보고서·최종 발표 자료·결과보고서를 작성했습니다.

[소스 코드 및 실행 방법](https://github.com/jo-d-h/Busan-Drone-Show)

## 💡 Project Ideas

| 프로젝트 | 해결하려는 문제 | 상태 |
| :--- | :--- | :--- |
| 🎓 **University Workspace** | 여러 곳에 흩어진 강의 자료, 과제 마감, 학습 일정을 한곳에서 관리합니다. | ![Next Project](https://img.shields.io/badge/Next%20Project-1D4ED8?style=flat-square) |
| ✈️ **Trip Workspace** | 여행 일정, 항공·숙소 가격, 식당 후보, 경비 정산을 한곳에서 관리합니다. 가격 모니터링과 근교 여행 추천도 확장 기능으로 구상하고 있습니다. | ![Concept](https://img.shields.io/badge/Concept-475569?style=flat-square) |
| 🚌 **개인화 통학·대중교통 앱** | 자주 타는 노선과 평소 통학 시간에 맞춰 출발 시점을 판단할 수 있도록 돕는 앱입니다. | ![Backlog](https://img.shields.io/badge/Backlog-475569?style=flat-square) |

## 🛠️ Tech Stack

| 분야 | 사용 기술 |
| :--- | :--- |
| Languages | ![Java](https://img.shields.io/badge/Java-B45309?style=flat-square&logo=openjdk&logoColor=white) ![Python](https://img.shields.io/badge/Python-306998?style=flat-square&logo=python&logoColor=white) ![C](https://img.shields.io/badge/C-374151?style=flat-square&logo=c&logoColor=white) ![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-334155?style=flat-square) |
| Backend & Database | ![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3F6212?style=flat-square&logo=springboot&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) |
| Cloud | ![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square) |
| Web Coursework | ![HTML5](https://img.shields.io/badge/HTML5-B93816?style=flat-square&logo=html5&logoColor=white) ![CSS](https://img.shields.io/badge/CSS-2563EB?style=flat-square&logo=css&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-854D0E?style=flat-square&logo=javascript&logoColor=white) ![PHP](https://img.shields.io/badge/PHP-555D9E?style=flat-square&logo=php&logoColor=white) |
| Vision & Graphics | ![OpenCV](https://img.shields.io/badge/OpenCV-374151?style=flat-square&logo=opencv&logoColor=white) ![OpenGL](https://img.shields.io/badge/OpenGL-467E9B?style=flat-square&logo=opengl&logoColor=white) |
| Tools | ![Git](https://img.shields.io/badge/Git-C2410C?style=flat-square&logo=git&logoColor=white) ![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white) ![Gradle](https://img.shields.io/badge/Gradle-02303A?style=flat-square&logo=gradle&logoColor=white) |
| IDEs & Notebooks | ![IntelliJ IDEA](https://img.shields.io/badge/IntelliJ%20IDEA-252525?style=flat-square&logo=intellijidea&logoColor=white) ![Visual Studio](https://img.shields.io/badge/Visual%20Studio-5C2D91?style=flat-square) ![Android Studio](https://img.shields.io/badge/Android%20Studio-166534?style=flat-square&logo=androidstudio&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-B45309?style=flat-square&logo=jupyter&logoColor=white) |

## 📚 Coursework & Practice

| 기록 | 내용 |
| :--- | :--- |
| [**university-coursework**](https://github.com/jo-d-h/university-coursework) | 2022년~2026년 1학기 대학 프로그래밍 실습 아카이브. |
| [**Problem_Solved**](https://github.com/jo-d-h/Problem_Solved) | ASCODE와 프로그래머스, 백준 온라인 코딩 문제 개인 풀이 모음 |
