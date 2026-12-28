# 주식 AI 분석 플랫폼

한국·미국 주식의 차트, 수급, 뉴스를 분석하고 모의투자를 제공하는 웹 서비스입니다.

**[포트폴리오 보기](https://jung-ji-su.github.io/portfolio/stock/)**

**[서비스 바로가기](https://stock-analyzer-opal-seven.vercel.app)** · 로그인 화면의 「로그인 없이 둘러보기」를 통해 일부 메뉴를 이용할 수 있습니다.

<p>
  <img src="images/market-map.png" height="420" alt="시장 지도 화면">
  <img src="images/deep-analysis.png" height="420" alt="종목 분석 화면">
  <img src="images/wiki.png" height="420" alt="주식 백과사전 화면">
</p>

## 개발 환경

| 구분 | 내용 |
|---|---|
| 기간 | 2026.04 ~ 진행 중 |
| 개발 인원 | 1인 |
| 언어 | JavaScript, SQL |
| 프론트엔드 | Next.js 16, React 19 |
| 백엔드 | Next.js API, Node.js 22 |
| 데이터베이스 | Oracle Autonomous DB 26ai, Firebase |
| AI | OpenRouter |
| 배포 | Vercel, Oracle Cloud VM, GitHub Actions |
| 개발 도구 | Claude Code |

## 주요 기능

- **종목 분석:** 차트·기술 지표·수급·뉴스 기반 점수 산출과 AI 해설
- **스캐너:** 조건별 종목 검색, 외국인·기관 연속 순매수 종목 탐색
- **시장 지도:** 업종별 시가총액과 등락률 시각화
- **유사 차트 검색:** 현재 차트와 유사한 과거 구간 탐색
- **관계 지도:** 함께 움직이는 종목 간 연관 관계 시각화
- **시황 브리핑과 캘린더:** 장 전·장중·마감 브리핑, 실적·배당 일정 제공
- **모의투자:** 가상 계좌 매매, AI 트레이더와 성과 비교
- **백테스트:** 약 2년간의 과거 데이터로 분석 점수 검증

<sub>화면은 2026년 6월 기준입니다.</sub>
