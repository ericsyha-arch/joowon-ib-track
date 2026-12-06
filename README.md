# 주원이 IB 트랙 (Joowon IB Track)

서울외국인학교(SFS) 중등부 G6 하주원의 ManageBac 성적·교사 피드백을 IB MYP 실라버스 축으로 정리한 화면입니다. GitHub Pages로 정적 배포된 버전입니다.

- `index.html` — 화면 전체(테마 ☀️/🌙, KOR/ENG 전환, 성적 추이 그래프, 실라버스 트랙, 맞춤 연습문제)
- `data.json` — 성적 피드백 카드·과목·추이 기록·아카이브 링크 스냅샷
- `drills.json` — 과제별 맞춤 연습문제

데이터는 스냅샷입니다. 원본은 Pickle 앱의 「주원이 IB 트랙」 미니앱이며, 갱신은 그쪽에서 이루어집니다.

## 가족 로그인 · 실시간 동기화 (Firebase)

- 이 페이지는 **가족 Google 계정 4개**(허용 목록은 `index.html`의 `ALLOWED_EMAILS`)로 로그인해야 열립니다.
- 「보완 학습 완료」 체크·NEW 열람 상태는 Firebase Realtime Database `state/shared`에 저장되어 PC·휴대폰·아내 기기 사이에 실시간으로 공유됩니다.
- 프로젝트·규칙·설정 값은 `docs/joowon_ib_track_firebase.md` 참고.
- `scripts/publish_joowon_ib_pages.sh`는 `data.json`·`drills.json`만 갱신하며 **`index.html`은 건드리지 않습니다**.

- 배포 주소: https://ericsyha-arch.github.io/joowon-ib-track/

<!-- 배포 확인용: 2026-12-06T05:28:06Z -->
