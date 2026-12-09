# 주원이 IB 트랙 (Joowon IB Track)

서울외국인학교(SFS) 중등부 G6 하주원의 ManageBac 성적·교사 피드백을 IB MYP 실라버스 축으로 정리한 화면입니다. GitHub Pages로 정적 배포된 버전입니다.

- `index.html` — 화면 전체(테마 ☀️/🌙, KOR/ENG 전환, 실라버스 트랙, 📊 성적 추이 그래프, 📚 예습 과정, 맞춤 연습문제)
- `data.json` — 성적 피드백 카드·과목·추이 기록·아카이브 링크 스냅샷
- `drills.json` — 과제별 맞춤 연습문제

데이터는 스냅샷입니다. 원본은 Pickle 앱의 「주원이 IB 트랙」 미니앱이며, 갱신은 그쪽에서 이루어집니다.

## 가족 로그인 · 실시간 동기화 (Firebase)

- 이 페이지는 **가족 Google 계정 4개**(허용 목록은 `index.html`의 `ALLOWED_EMAILS`)로 로그인해야 열립니다.
- 「보완 학습 완료」 체크·NEW 열람 상태는 Firebase Realtime Database `state/shared`에 저장되어 PC·휴대폰·아내 기기 사이에 실시간으로 공유됩니다.
- **📚 예습 과정 탭(2026-12-08)의 예습 완료 체크(`prep_done:`)·열람(`prep_seen:`)도 같은 `state/shared`에 실시간 동기화됩니다(2026-12-09).** 한 기기에서 예습 완료를 누르면 다른 기기의 `NEW N` 배지·과목 내 `✅ 완료된 예습 과정` 아카이브가 즉시 갱신됩니다.
  - `state/shared/{done,seen,prep_done,prep_seen}/<id>` = `"1" | "0"` — 화면의 localStorage 키 접두사와 1:1 대응(`SYNC_BUCKETS`).
  - 첫 접속 시 이 기기의 기존 체크(`=1`) 중 서버에 없는 것은 자동으로 올려 승계합니다.
- 프로젝트·규칙·설정 값은 `docs/joowon_ib_track_firebase.md` 참고.
- `scripts/publish_joowon_ib_pages.sh`는 `data.json`·`drills.json`만 갱신하며 **`index.html`은 건드리지 않습니다**.
- **📚 예습 과정 탭(2026-12-08)**: 새 챕터 예습 카드(`PREP_DATA`), 과목 필터·검색·`prep_done:`/`prep_seen:` 체크가 `index.html` 안에 들어 있습니다. 미니앱 쪽 페이지(`mini-apps/grade-feedback/index.html`)와 같은 블록이므로, 예습 카드를 고칠 때는 두 파일을 함께 고쳐 커밋해야 합니다. 예습 체크 상태는 이 페이지에서는 Firebase로 동기화되지만, Pickle 앱 안의 미니앱 페이지(`mini-apps/grade-feedback/index.html`)는 로그인 없는 로컬 버전이라 그 기기의 `localStorage`에만 저장됩니다(구조·동작은 동일).

- 배포 주소: https://ericsyha-arch.github.io/joowon-ib-track/

<!-- 배포 확인용: 2026-12-06T05:28:06Z -->
