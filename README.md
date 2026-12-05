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
| **AI 기반 지능형 침수 감지 및 도로 안전 관리 시스템** | 센서와 기상 데이터를 활용해 시설의 침수 위험을 모니터링하는 팀 캡스톤 | ![In Progress](https://img.shields.io/badge/In%20Progress-1D4ED8?style=flat-square) |
| [**NotiFilter**](https://github.com/jo-d-h/NotiFilter) | 안드로이드 사용자를 위한 개인 맞춤형 온디바이스 알림 필터 | ![Early Development](https://img.shields.io/badge/Early%20Development-1D4ED8?style=flat-square) |
| [**부산의 밤, 빛으로 잇다**](https://github.com/jo-d-h/Busan-Drone-Show) | 부산의 바다와 도시를 6개 장면으로 표현한 2,500대 규모의 3D 드론쇼 시뮬레이션 | ![Completed](https://img.shields.io/badge/Completed-166534?style=flat-square) |

### AI 기반 지능형 침수 감지 및 도로 안전 관리 시스템에서 맡은 일

- 시설·장치·센서 측정값 등을 관리하는 MySQL 테이블 12개를 설계하고, 로컬과 Azure 개발 환경에 적용해 주요 제약조건을 확인했습니다.
- 센서 수신 API에 잘못된 입력을 보내 오류 응답을 확인하고, 동일 요청을 다시 보내도 로컬 DB에 측정값이 중복 저장되지 않는지 검증했습니다.
- 팀원이 개발 환경을 재현할 수 있도록 ERD, DB 적용 절차, API 요청 예시를 정리했습니다.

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
