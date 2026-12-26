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
| **AI 기반 지능형 침수 감지 및 도로 안전 관리 시스템** | 카메라로 지하차도·터널의 침수 위험을 감지하고 경보, 관제, 대응 기록으로 연결하는 팀 캡스톤 | ![Completed](https://img.shields.io/badge/Completed-166534?style=flat-square) |
| [**부산의 밤, 빛으로 잇다**](https://github.com/jo-d-h/Busan-Drone-Show) | 부산의 바다와 도시를 6개 장면으로 표현한 2,500대 규모의 3D 드론쇼 시뮬레이션 | ![Completed](https://img.shields.io/badge/Completed-166534?style=flat-square) |

### AI 기반 지능형 침수 감지 및 도로 안전 관리 시스템

> 4인 팀 캡스톤 · **백엔드, DB, Azure 운영 담당** · 2026년 2학기

![Java 17](https://img.shields.io/badge/Java%2017-B45309?style=flat-square&logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3F6212?style=flat-square&logo=springboot&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square) ![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-A22846?style=flat-square&logo=raspberrypi&logoColor=white)

[![개발 기록 velog](https://img.shields.io/badge/velog-%EA%B0%9C%EB%B0%9C%20%EA%B8%B0%EB%A1%9D-087F5B?style=flat-square&logo=velog&logoColor=white)](https://velog.io/@dhcho/series/Capstone-Project)

지하차도 카메라 사진을 AI가 정상·주의·경고·위험으로 판정하면, 관리자에게 경보를 보내고 대응까지 기록하는 시스템입니다. 
저는 **AI의 판정을 믿을 수 있는 경보로 바꾸는 백엔드**와, 사진이 끊기지 않고 서버에 도착하게 하는 **전송·운영 구조**를 맡았습니다.

#### 🙋 내가 해결한 문제

| 문제 | 내가 한 일 | 결과 |
| :--- | :--- | :--- |
| 물결·반사 때문에 사진 한 장의 판정이 틀릴 수 있음 | 같은 단계가 **상향 4장, 하향 5장 연속**일 때만 확정. 신뢰도 0.6 미만, 분석 실패, 10초 지난 사진은 제외 | 순간 오판이 바로 경보로 이어지지 않음 |
| 같은 경보 메일이 반복되면 중요한 알림을 놓침 | 역할별로 수신 단계를 나누고 **30분 중복 억제**. 새 사건의 첫 위험 경보는 예외로 발송 | 발송 21건, 중복 억제 10건, 실패 0건 |
| 사진이 노트북을 거쳐 노트북이 꺼지거나 IP가 바뀌면 중단됨 | 라즈베리파이가 **Azure에 직접 접속**하도록 변경. 서비스 자동 재시작, 네트워크 자동 전환 구성 | Wi-Fi 단절과 재부팅 후 자동 복구 확인 |
| 시설과 역할마다 볼 수 있는 정보가 달라야 함 | MySQL 스키마와 Spring Boot API 설계. **배정된 시설만** 조회하도록 권한 적용 | 판정, 경보, 조치, 알림 이력을 한 흐름으로 추적 |

#### 👥 담당 범위

| 구분 | 내용 |
| :--- | :--- |
| **단독** | 단계 확정·경보·이메일, DB 설계와 API, 라즈베리파이 → Azure 전송, 서버 배포·운영 |
| **공동** | 시연용 수조 제작, 카메라 설치, 학습 사진 촬영, 대시보드 API 연동·배포 |
| **팀원** | AI 판정 모델(YOLO·OpenCV), 대시보드 화면, LLM 보고서 생성 |

#### 🏆 팀 결과

- 수조 시험에서 물을 채우자 **주의 → 경고 → 위험**이 차례로 확정되고, 단계마다 이메일 수신까지 확인했습니다.
- 교내 콜라보 프로젝트 경진대회 **최우수상** · 캡스톤디자인 경진대회 **최우수상** · 2차 모두의 창업 1라운드 참가

### 부산의 밤, 빛으로 잇다 · 3D 드론쇼 시뮬레이션

> 3인 팀 · **팀장, 스토리텔링·통합 담당** · 비주얼컴퓨팅 수업 (2026.11 ~ 2026.12)

![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white) ![OpenGL](https://img.shields.io/badge/OpenGL-467E9B?style=flat-square&logo=opengl&logoColor=white) ![GLSL](https://img.shields.io/badge/GLSL-334155?style=flat-square)

[![시연 영상 YouTube](https://img.shields.io/badge/YouTube-%EC%8B%9C%EC%97%B0%20%EC%98%81%EC%83%81-FF0000?style=flat-square&logo=youtube&logoColor=white)](https://youtu.be/J2JbHlOS91s) [![6개 장면 미리보기](https://img.shields.io/badge/GitHub-%EC%9E%A5%EB%A9%B4%20%EB%AF%B8%EB%A6%AC%EB%B3%B4%EA%B8%B0-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/jo-d-h/Busan-Drone-Show/blob/main/Preview/scenes_overview.png)

가상 드론 2,500대로 부산의 바다와 도시를 6개 장면으로 그리는 드론쇼 시뮬레이션입니다. 팀장으로서 **6개 장면을 하나의 이야기와 시간표로 잇고**, 세 명이 나눠 만든 코드를 **하나의 공연으로 통합**했습니다.

#### 🙋 내가 해결한 문제

| 문제 | 내가 한 일 | 결과 |
| :--- | :--- | :--- |
| 서로 다른 6개 장면이 따로 놀면 한 편의 공연으로 보이지 않음 | 파도 → 부기 → 컨테이너선 → 광안대교 → 영화의전당 → 피날레 순서와, **앞 장면의 빛이 다음 장면이 되는 전환** 설계 | 바다에서 도시로 이어지는 하나의 스토리 |
| 드론 속도·가속도에 상한을 두자 공연이 175초까지 늘어남 | 원인이 짧은 날갯짓 주기와 불꽃 확산 시간임을 찾아 조정하고, **시간표 재설계와 1.6배속 재생** 결정 | 시뮬레이션 147초, 화면 **약 92초**로 완성 |
| 대형·이동·배경·조명을 세 명이 따로 개발함 | 코드 구조와 담당 범위를 나누고, 변경 사항을 단위별로 확인하며 통합 | 최종본 8,829개 구간에서 최소 간격 2m 위반 **0건** 확인 |
| 모든 장면의 빛이 같으면 장면별 특징이 약함 | 장면별 블룸 강도와 **광안대교 케이블을 따라 흐르는 LED** 연출 추가 | 장면마다 다른 야간 조명 표현 |

#### 👥 담당 범위

| 구분 | 내용 |
| :--- | :--- |
| **내 담당** | 기획·장면 구성, 시간표와 점등 전환, 코드 통합, 제안서·중간보고서·발표 자료·결과보고서 작성 |
| **팀원** | 드론 대형 좌표와 이동 경로, 속도 상한·충돌 검사 구현, 해운대 배경, 카메라, 불꽃 연출 |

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
