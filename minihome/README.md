# 커플 미니홈피

공유 캘린더를 중심으로 일정과 일상을 함께 기록하는 커플 전용 모바일 웹앱(PWA)입니다.

**[포트폴리오 보기](https://jung-ji-su.github.io/portfolio/minihome/)**

## 공유 캘린더

<p>
  <img src="images/calendar.jpg" width="250" alt="월별 일정 화면">
  <img src="images/calendar-day.jpg" width="250" alt="날짜별 상세 화면">
  <img src="images/calendar-work.jpg" width="250" alt="근무표 화면">
</p>

- **일정:** 기념일·데이트·개인 일정 분류, 참여자·장소·메모·중요 표시, 여러 날짜 일괄 등록
- **근무표:** 버튼 하나로 일정과 3교대 근무표 전환, 월별 근무 횟수 집계
- **공휴일:** 2026~2030년 법정 공휴일과 대체공휴일 표시
- **날짜별 기록:** 해당 날짜의 사진, 일기, 타임캡슐을 캘린더에서 바로 확인
- **알림:** 일정 등록 알림, 월요일 주간 일정 요약, 중요 일정 D-90부터 D-1까지 단계별 알림

## 개발 환경

| 구분 | 내용 |
|---|---|
| 기간 | 2026.04 ~ 진행 중 |
| 개발 인원 | 1인 |
| 언어 | JavaScript |
| 프론트엔드 | React 19, Vite, MUI, Canvas |
| 백엔드 | Firebase Cloud Functions (Node.js) |
| 데이터베이스·저장소 | Firestore, Firebase Storage |
| 알림 | Firebase Cloud Messaging, Service Worker |
| 배포 | Firebase Hosting, 아이폰 홈 화면 설치(PWA) |
| 개발 도구 | Claude Code |

## 그 밖의 기능

- **일상:** 사진 일기와 댓글, 예약 편지, 쿠폰, 버킷리스트
- **오늘의 질문:** 두 사용자가 모두 답변하면 공개되는 일일 문답
- **월간 잡지:** 매달 1일, 지난달 기록을 모아 자동 발행
- **네컷 사진:** 앱 내 촬영, 프레임 선택, 이미지 합성
- **미니룸:** 가구 배치, 벽지·바닥 변경, 캐릭터 의상, 배경음악, 방명록
- **농장:** 텃밭·꽃밭·목장 운영과 요리, 시간대·계절별 배경 변화
- **게임:** 미니게임, 방탈출 테마 5종
- **알림:** 푸시 알림, 앱 아이콘 배지로 읽지 않은 알림 수 표시

<p>
  <img src="images/room.jpg" height="420" alt="방 꾸미기 화면">
  <img src="images/closet.png" height="420" alt="옷과 소품을 모아 둔 가방 화면">
</p>

<img src="images/farm-time.png" alt="농장의 아침, 낮, 저녁, 밤">

<sub>화면은 테스트 데이터로 촬영했습니다.</sub>
