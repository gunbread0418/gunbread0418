# 임건빈

Java와 Spring Boot로 상담원 자동 배정과 위치 기반 검색 API를 개발했습니다.<br>
AWS EC2에 개발·운영 환경을 구성하고, Jenkins와 Docker Compose로 빌드부터 배포 후 상태 확인까지 자동화하는 CI/CD 파이프라인을 구축했습니다.

## 팀 프로젝트

| 프로젝트 | 담당 역할 및 주요 성과 |
| --- | --- |
| [**HearO**](https://github.com/gunbread0418/hearO)<br>콜센터 상담 지원 | **대기열·상담원 배정** · Redis Sorted Set으로 대기 순서를 관리하고 WebSocket으로 순위 변경을 알렸습니다. 고객이 남긴 상담 평점과 상담원의 제품군별 경험을 [자동 배정 기준](https://github.com/gunbread0418/hearO/blob/main/backend/src/main/java/com/ssafy/hearo/domain/matching/service/CounselorScoreService.java)에 반영했습니다. |
| [**댕동여지도**](https://github.com/gunbread0418/daengdong)<br>반려견 산책 앱 | **위치 기반 API·배포 인프라** · PostGIS로 산책 위치에서 지정한 반경 안의 [위험 구역을 조회하는 API](https://github.com/gunbread0418/daengdong/blob/main/backend/src/main/java/com/e108/be/domain/safety/repository/RiskReportRepository.java)를 구현했습니다. EC2에서는 개발·운영 환경을 분리하고 [Jenkins로 Docker 컨테이너 배포와 상태 확인](https://github.com/gunbread0418/daengdong/blob/main/backend/Jenkinsfile)을 자동화했습니다. |
| [**WISH**](https://github.com/gunbread0418/WISH)<br>아이와 보호자를 위한 활동 서비스 | **활동 기록 API·통계 쿼리 개선** · [체조 동작의 관절 좌표를 저장하는 API](https://github.com/gunbread0418/WISH/blob/main/backend/src/main/java/com/comong/backend/domain/exercise/service/ExerciseSessionService.java)를 [보호자 화면의 3D 다시 보기](https://github.com/gunbread0418/WISH/blob/main/frontend/apps/guardian/src/features/dashboard/components/Character3D.tsx)와 연결했습니다. PostgreSQL에 [날짜 기준 인덱스](https://github.com/gunbread0418/WISH/commit/460bfa38e4a0c4a1107c75988a927c7350a62273)를 추가한 뒤, 14만 4천 건의 테스트 데이터에서 평상일 음악 활동 집계 시간이 **20.48ms에서 3.60ms**로 줄었습니다(각 3회 측정 중앙값). |

## 기술 스택

### Backend

![Java 17](https://img.shields.io/badge/Java_17-B45309?style=for-the-badge&logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-467327?style=for-the-badge&logo=springboot&logoColor=white) ![Spring Security](https://img.shields.io/badge/Spring_Security-467327?style=for-the-badge&logo=springsecurity&logoColor=white) ![JPA](https://img.shields.io/badge/JPA-4F6652?style=for-the-badge)

### Database & Cache

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=for-the-badge&logo=postgresql&logoColor=white) ![PostGIS](https://img.shields.io/badge/PostGIS-38684A?style=for-the-badge) ![MySQL](https://img.shields.io/badge/MySQL-35677E?style=for-the-badge&logo=mysql&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-A52E2A?style=for-the-badge&logo=redis&logoColor=white)

### Infra & DevOps

![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge) ![Docker](https://img.shields.io/badge/Docker-1769A4?style=for-the-badge&logo=docker&logoColor=white) ![Jenkins](https://img.shields.io/badge/Jenkins-81444D?style=for-the-badge&logo=jenkins&logoColor=white) ![Nginx](https://img.shields.io/badge/Nginx-16733F?style=for-the-badge&logo=nginx&logoColor=white)

## 학력 및 교육

| 구분 | 학교·과정 | 기간 | 이수 내용 |
| --- | --- | --- | --- |
| 학력 | 동아대학교 컴퓨터공학과 | 2018.03 – 2025.02 | 졸업 · 학점 4.19/4.5 |
| 교육 | 삼성 청년 SW·AI 아카데미(SSAFY) 14기 | 2025.07 – 2026.06 | 수료 · Java와 Spring을 활용한 웹 개발, 팀 프로젝트 3개 수행 |

## 자격증

| 자격명 | 발급 기관 | 취득 시기 |
| --- | --- | --- |
| SQL 개발자(SQLD) | 한국데이터산업진흥원 | 2025.12 |
| 정보처리기사 | 한국산업인력공단 | 2025.06 |
