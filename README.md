# MBTI 탈출 게임 — 8방 × 20스텝 (로컬 완제품)

> 상태: **로컬 완성 · 전수 검증 완료.** Cloudflare Pages 배포 / GitHub push / 앱팩 포탈 반영 / 애드센스·서치콘솔 등록은 **아직 안 함** (지시대로 로컬 산출물만).

## 산출물

| 경로 | 설명 |
|---|---|
| `index.html` | 단독 실행 앱. CSS·JS 인라인, 외부 CDN·폰트·이미지 **0**. `data/` 스크립트 2개만 로드 |
| `data/rooms-eins.js` | E·I·N·S 방 데이터 (80스텝) — 수정 없음 |
| `data/rooms-tfjp.js` | T·F·J·P 방 데이터 (80스텝) — 수정 없음 |
| `data/verify-eins.js` · `data/verify-tfjp.js` | 입력 데이터 스키마 검사기 (node 필요) |
| `verify_all.py` | Playwright E2E 전수 검증 (모바일 390×844 @2x · PC 1280×800) |
| `verify-report.json` | 최종 E2E 결과 원본 (assert 1,971건 · 콘솔/페이지 에러 0 · 가로 넘침 0) |
| `verify.log` | 최종 실행 로그 |
| `screenshots/` | 필수 7장 + 추가 13장 = 20장 (시각 검수 완료) |

## 로컬 실행

```bash
cd mbti-escape-game
python3 -m http.server 8000
# http://127.0.0.1:8000/index.html
```

- `file://`로 열어도 동작하지만, 딥링크 쿼리 정리(`history.replaceState`)·클립보드 복사는 로컬 서버에서 가장 안정적입니다.
- 딥링크: `index.html?room=E` ~ `?room=P` (친구 공유 링크. 잠긴 방이어도 바로 도전 허용, 클리어 시 기록 저장 + 반대방 해금)

## 구현 기능

1. **첫 입장 온보딩**: E/I · S/N · T/F · J/P 4글자 토글 → 내 MBTI 확정. 예) `ESTJ` → E·S·T·J 4방 먼저 오픈, 반대 I·N·F·P 4방은 잠금(`🔒 E방 클리어 시 해금`). 로비 상단 `ESTJ 변경` 버튼으로 언제든 변경.
2. **정반대 방 해금**: 방 클리어 시 `opposite` 방 자동 언락 (`E↔I`, `S↔N`, `T↔F`, `J↔P`). 결과 카드에 `🔓 I방이 새로 열렸어요!` + `방금 열린 I방 바로 도전` CTA. 로비 복귀 시 새로 열린 방에 `NEW` 펄스.
3. **딥링크** `?room=X` (E~P): 잠겨 있어도 바로 도전 허용. 첫 방문(프로필 없음)도 온보딩 없이 그 방으로 직행.
4. **20스텝 엔진 (9종 기믹)**: `bubble` · `choice` · `multi(select/exclude)` · `order` · `match(+F13 followUp)` · `keypad` · `dials(2~4단)` · `slots` · `contradict`.
   - 상단 CH 1~4 진행 바 + `n / 20`, 장 시작(1·6·11·16)마다 챕터 타이틀 배너 전환
   - 소품 UI: `chat` · `memo` · `receipt` · `table` · `timeline` · `none`
   - 오답: 흔들림 + 붉은 보더 + `wrongFeedback` 토스트/인라인 / 정답: `explain` 해설 + `clue` 트레이 비행 애니메이션
   - 힌트 토글(스텝당 1회 카운트), Web Audio 효과음(딸깍/키/오답/정답/단서/문 열림/해금) + 우상단 ON/OFF
5. **결과 카드**: 시간 · 실수 · 힌트 · `room.grades` 기반 등급(Lv.1~5) · `grade.line` · `room.resultLine` · 모은 단서 20개 · 해금 배너/CTA · `다른 방 도전하기` / `이 방 다시 도전` / `결과 텍스트 복사`
6. **8방 마스터 카드**: 8방 올클리어 시 로비 상단에 표시 — 본캐 MBTI · 평균 등급 · 방별 Lv/시간/실수·힌트 · `공유용 텍스트 복사`
7. **저장 키**: `mbti-escape-profile-v1` · `mbti-escape-records-v1` · `mbti-escape-sound-v1`
8. **외부 의존 0** · 모바일 390px / PC 1280px 반응형

## 검증

```bash
cd mbti-escape-game
python3 verify_all.py
```

- 모바일 390×844: ESTJ 온보딩 → 8방 160스텝 전부 실제 UI 조작 완주
  - E방 오답 트랩 1회 → Lv.4, 결과 카드 `🔓 I방` 해금 배너, 결과 복사
  - I방: 9종 기믹 전부 오답→정답(실수 9) + 힌트 토글(힌트 1) → Lv.1
  - S방: `방금 열린 N방 바로 도전` CTA
  - F방: F13 `followUp` 오답→정답(실수 1)
  - P방: `이 방 다시 도전`
  - 8방 마스터 카드 + 공유 텍스트 복사 + MBTI 변경(ESTJ→ISTP) 저장
- PC 1280×800: 8방 160스텝 클린 완주 (전부 Lv.5) + 전 스텝 가로 넘침 검사
- 딥링크 첫 방문 `?room=F`: 온보딩 없이 F방 진입, 로비 복귀 시 온보딩 표시
- 결과: **assert 1,971/1,971 통과 · 콘솔 에러 0 · 페이지 에러 0 · 가로 넘침 359/359 통과 · 스텝 완료 320회(160 모바일 + 160 PC, 160개 고유 스텝 전부)**

## 다음 단계 (아직 안 한 것)

- Cloudflare Pages 배포 (`/mbti-escape` 슬러그 등)
- GitHub 커밋/푸시
- 앱팩 포탈 카드 등록
- 애드센스 코드·`ads.txt` 및 서치콘솔 등록·`sitemap.xml` 제출
