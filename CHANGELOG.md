# 비서툰 웹 연재관 CHANGELOG

`https://toon.biseoting.my` (리포 `malulungsoft/biseotoon`, `main`, Vercel 커스텀 도메인) 버전 기록.
- 버전 규칙: MAJOR.MINOR.PATCH — 화면·기능 구조가 바뀌면 MINOR(사람이), 새 화·컷 반영 같은 콘텐츠 갱신은 PATCH +1(매일 04:30 자동 파이프라인).
- 매일 04:30 `work/biseotoon_sync/sync.py`가 `data.js`·`images/`를 갱신 → `git commit`·`git push origin main` → Vercel 자동 배포. 실패 시 롤백하고 버전을 올리지 않는다.

| 버전 | 날짜 | 변경 내용 | 비고 |
| --- | --- | --- | --- |
| 0.4.3 | 2026-12-22 | w1 「회귀 7회차 영애」 3화 「정원의 티 테라스」 10컷 공개 (새 스트립 `images/w1_ep03.webp`, 800×10670) | |
| 0.4.2 | 2026-12-22 | w1 「회귀 7회차 영애」 2화 「파혼의 무도회」 10컷 공개 (새 스트립 `images/w1_ep02.webp`, 800×10670) | |
| 0.4.1 | 2026-12-22 | 도메인 전환: `biseotoon.vercel.app` → `https://toon.biseoting.my` (canonical·og:url·og:image·robots·sitemap). 스토어 초경량 허브 v0.4.1과 버전 정렬 | |
| 0.4.0 | 2026-12-22 | 매일 04:30 자동 갱신을 GitHub 자동 커밋·푸시(→ Vercel 자동 배포)로 전환. 스토어 초경량 허브 v0.4.0과 버전 정렬 | |
