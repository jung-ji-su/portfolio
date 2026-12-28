# MetroHub

서울 지하철의 실시간 열차 위치, 도착 정보, 경로를 제공하는 모바일 웹 서비스입니다.

**[포트폴리오 보기](https://jung-ji-su.github.io/portfolio/metrohub/)**

<p>
  <img src="images/line-map.png" height="420" alt="2호선 실시간 노선도 화면">
  <img src="images/route.png" height="420" alt="강남에서 광화문까지 경로 화면">
</p>

## 개발 환경

| 구분 | 내용 |
|---|---|
| 기간 | 2026.05 ~ 2026.06 |
| 개발 인원 | 1인 |
| 언어 | Java 17, Python, JavaScript, SQL |
| 프론트엔드 | SvelteKit 5, Tailwind CSS |
| 백엔드 | Spring Boot 3.2, Spring Security, MyBatis |
| 데이터베이스 | MySQL 8 |
| 메시징 | Apache Kafka |
| 배포 | Docker, Kubernetes, Jenkins, GitHub Actions, Render, Vercel |
| 개발 도구 | Claude Code |

## 주요 기능

- **실시간 노선도:** 호선별 열차 위치와 운행 방향 표시
- **역 정보:** 도착 예정 열차, 시간대별 혼잡도 제공
- **경로 탐색:** 최소 환승 경로와 예상 소요 시간 안내
- **알림:** 관심 호선 구독, 실시간 혼잡 알림
- **커뮤니티:** 호선별 게시판, 댓글, 좋아요
- **민원:** 역과 열차 민원 접수, 처리 상태 조회

<sub>화면의 열차 위치는 테스트 데이터로 촬영했습니다.</sub>
