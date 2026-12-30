![Hi! I'm DongHyun Cho](https://capsule-render.vercel.app/api?type=waving&color=55F5F8&height=190&section=header&text=Hi%21%20I%27m%20DongHyun%20Cho&fontSize=42&fontColor=FFFFFF)

## 👋 About Me

**조동현 · Backend Developer**

AI의 판정을 **믿을 수 있는 경보**로 바꾸는 백엔드를 만들었습니다.
Java·Spring Boot·MySQL로 API와 DB를 설계하고, Azure에 배포해 운영한 경험이 있습니다.

동의대학교 응용소프트웨어공학 전공

[![velog](https://img.shields.io/badge/velog-dhcho-087F5B?style=flat-square&logo=velog&logoColor=white)](https://velog.io/@dhcho)
<!-- 이메일을 공개하려면 아래 주소를 바꾸고 주석을 풀어 주세요.
[![Email](https://img.shields.io/badge/Email-B42318?style=flat-square&logo=gmail&logoColor=white)](mailto:이메일주소)
-->

## 📁 대표 프로젝트

### AI 기반 지능형 침수 감지 및 도로 안전 관리 시스템

지하차도 카메라 사진을 AI가 4단계로 판정하면, 관리자에게 경보를 보내고 대응까지 기록하는 시스템입니다.

**4인 팀 캡스톤 · 백엔드, DB, Azure 운영 담당** · 2026년 2학기

![Java 17](https://img.shields.io/badge/Java%2017-B45309?style=flat-square&logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3F6212?style=flat-square&logo=springboot&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square) ![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-A22846?style=flat-square&logo=raspberrypi&logoColor=white)

[![개발 기록 velog](https://img.shields.io/badge/velog-%EA%B0%9C%EB%B0%9C%20%EA%B8%B0%EB%A1%9D-087F5B?style=flat-square&logo=velog&logoColor=white)](https://velog.io/@dhcho/series/Capstone-Project)

![침수 감지 시스템 구조도: 라즈베리파이가 보낸 사진을 Azure의 AI 서버가 판정하고, Spring Boot가 단계를 확정해 이메일과 대시보드로 전달](./images/flood-architecture.png)

- **오판이 경보로 이어지는 문제 방지**: 같은 단계가 상향 4장, 하향 5장 연속일 때만 확정하고, 신뢰도가 낮거나 오래된 사진은 제외했습니다.
- **반복 경보 메일 억제**: 30분 중복 억제를 적용하되 새 사건의 첫 위험 경보는 바로 보냅니다. 발송 21건, 중복 억제 10건, 실패 0건을 기록했습니다.
- **노트북에 의존하던 전송 구조 개선**: 라즈베리파이가 Azure에 직접 접속하도록 바꾸고, Wi-Fi 단절과 재부팅 후 자동 복구를 확인했습니다.
- **시설별 접근 권한 적용**: 배정된 시설만 조회할 수 있게 하고, 판정·경보·조치·알림 이력을 한 흐름으로 추적하도록 DB와 API를 설계했습니다.

🏆 교내 콜라보 프로젝트 경진대회 **최우수상** · 캡스톤디자인 경진대회 **최우수상**

## 🎆 다른 프로젝트

### 부산의 밤, 빛으로 잇다 · 3D 드론쇼 시뮬레이션

<a href="https://youtu.be/J2JbHlOS91s"><img src="https://raw.githubusercontent.com/jo-d-h/Busan-Drone-Show/main/Preview/scenes_overview.png" alt="드론쇼 6개 장면 미리보기" width="560"></a>

가상 드론 2,500대로 부산을 6개 장면에 담은 시뮬레이션입니다. 팀장으로서 장면 전환과 시간표를 설계하고, 세 명이 나눠 만든 코드를 약 92초의 공연 하나로 통합했습니다.

**3인 팀 · 팀장, 스토리텔링·통합 담당** · 2026.11 ~ 2026.12

![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white) ![OpenGL](https://img.shields.io/badge/OpenGL-467E9B?style=flat-square&logo=opengl&logoColor=white) ![GLSL](https://img.shields.io/badge/GLSL-334155?style=flat-square)

[![시연 영상 YouTube](https://img.shields.io/badge/YouTube-%EC%8B%9C%EC%97%B0%20%EC%98%81%EC%83%81-B42318?style=flat-square&logo=youtube&logoColor=white)](https://youtu.be/J2JbHlOS91s) [![코드 GitHub](https://img.shields.io/badge/GitHub-%EC%BD%94%EB%93%9C-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/jo-d-h/Busan-Drone-Show)

## 🛠️ Tech Stack

| 구분 | 기술 |
| :--- | :--- |
| **주력** | ![Java](https://img.shields.io/badge/Java-B45309?style=flat-square&logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3F6212?style=flat-square&logo=springboot&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square) |
| **사용 경험** | ![Python](https://img.shields.io/badge/Python-306998?style=flat-square&logo=python&logoColor=white) ![C](https://img.shields.io/badge/C-374151?style=flat-square&logo=c&logoColor=white) ![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-854D0E?style=flat-square&logo=javascript&logoColor=white) ![PHP](https://img.shields.io/badge/PHP-555D9E?style=flat-square&logo=php&logoColor=white) ![OpenCV](https://img.shields.io/badge/OpenCV-374151?style=flat-square&logo=opencv&logoColor=white) ![OpenGL](https://img.shields.io/badge/OpenGL-467E9B?style=flat-square&logo=opengl&logoColor=white) |
| **도구** | ![Git](https://img.shields.io/badge/Git-C2410C?style=flat-square&logo=git&logoColor=white) ![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white) ![Gradle](https://img.shields.io/badge/Gradle-02303A?style=flat-square&logo=gradle&logoColor=white) |
| **더 공부하고 싶은 분야** | ![Data Engineering](https://img.shields.io/badge/Data%20Engineering-475569?style=flat-square) ![Public Data](https://img.shields.io/badge/Public%20Data-475569?style=flat-square) ![GIS](https://img.shields.io/badge/GIS-475569?style=flat-square) |

## 📚 Coursework & Practice

- [**Problem_Solved**](https://github.com/jo-d-h/Problem_Solved): 코딩 문제 565개 풀이 (백준 122, 프로그래머스 62 중 MySQL 57, 학과 코딩 사이트(ASCODE) 381)
- [**university-coursework**](https://github.com/jo-d-h/university-coursework): 2022년부터 2026년 2학기까지의 수업 실습 코드
