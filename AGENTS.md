# Hidden Matgo (히든 맞고) v3.0.08 작업 메모

## v3.0.08 (2026-12-25) — 대개편(12항목 + 참고 영상 디테일 6종 + ×2/×4 표기·상한)

- 버전: `<title>히든맞고 v3.0.08</title>` / `.version` `v3.0.08 · 체험판` / eyebrow `HIDDEN MATGO v3.0.08 · CHARACTER SELECT`. CSS는 `<style>` 맨 끝 v3.0.08 `@media (orientation:landscape)` 블록(`/workspace/work/v3008/v308.css`), 패치 스크립트 `/workspace/work/v3008/patch_v308.py`(v3.0.07 `index_v307.html` 원본에서 매번 재적용).
- **격자**: `.table/.arena` 3열(`1fr | --p-eatcol | --p-rail(15cqw,118~214px)`)×5행 `cpuEat cpuCol cpuProfile / shared cpuCol mission / shared sp youProfile / youEat youCol infoActions / hand youCol dock`. `.top-band`(행1-2)·`.bottom-band`(행3-5)는 열3에서 `display:flex;flex-direction:column`(DOM 이동 없음) → 상대 프로필·미션·내 프로필·도구·도크가 우측 레일. `#gameInfo` 가로형 숨김.
- **HTML 추가**: `#cpuEatCol/#youEatCol(.eat-col)`, `#bigBoardBadge`, `#youYakNear`, `#autoPlay`, `#missionMult/#missionStamp`, `#goDialog .choice-gauge/#goPeekButton/#goWarning`.
- **JS**: `render()`(그룹 `.cap-count/.cap-score` 박스 · `renderEatCols/renderBigBoardBadge/renderYakNear/renderPenaltyBadges/renderAutoButton` · 바닥패 `--sc-x/y/r` 분산), `renderPenaltyBadges`(가로형은 띠 맨 앞으로 이동·`v308PenaltyHosts` 캐시 — 띠 replaceChildren 때 분리돼도 참조 유지), `renderDrawPile`(층수 `ceil(remaining/4)`, `--pile-dx/dy/sy`), `placeCardPreview`(가로형 항상 `stack-up`), `v3FitCardTiersNow`(공용 존 높이 기준 `floor-h`, `v308FitEatStrips` 동적 겹침), `chooseTimed`(게이지 `--gauge-ms`), `checkScore`(`data-go-level`, `has-warn`+경고 말풍선, 더블 버튼 ×2/×4·비활성, peek 초기화), `finishThreePpeok`(×4 상한), `finish`(따따블/더블 라벨·큰판승 `big-win`·`그만치기`), `begin`+`applyTurnShake`(`shakeCount`), `v308InitV308`.
- **주의(검증 환경)**: 이 컨테이너 `/tmp`가 128MB tmpfs라 Playwright Chromium(`--disable-dev-shm-usage`)이 2340×1080에서 `/tmp`를 채우면 `Target crashed`가 난다 — `TMPDIR=/workspace/work/v3008/tmpch`로 실행할 것(코드 문제 아님, v3.0.07 기준에서도 동일 조건 확인).
- **검증**(`/workspace/work/v3008/verify_v308.js`·`probe_v308.js`, 결과 `verify_v308.json`·`probe_v308.json`, 스크린샷 `work/v3008/shots/`, `work/v3008_shots/`): `node --check` 2개 통과. 5해상도(2340×1080·1920×1080·1280×720·844×390·740×360) 자동 대국 완주(result true, 369/243/285/384/304스텝) — 콘솔·page 에러 0, 요청 실패 0, 가로/세로 오버플로 0px, 보드/먹은패 넘침 0px, 매 프레임 겹침(배너↔먹은패·레일, 큰판배지↔안내/바닥패, 족보임박↔안내/바닥패, 광박/피박↔띠, 미션↔레일) 모두 0px, 패 설명 TTS 0건, 자동 치기 5~8턴 자동 진행(스턱 0). 특수 검증: 광박+피박 배지, `! 스톱하세요!` 말풍선(844×390 326~367, 740×360 312~353 < 뷰포트), 3고 주황 버튼, `큰판 16점`(불꽃), 미션 `성공` 도장, `큰판승!` 결과 리본, peek 모드.
- **미반영/과제**: 결과 화면에서의 사후 `그만치기/묻고 더블` 선택(현재는 기존대로 고/스톱·쓰리뻑 팝업에서 선택, ×4 상한·명칭·배지 적용)은 다음 버전(v3.0.09)으로 분리 대기.

## v3.0.07 (2026-12-25) — 상단 연출 배너 안전 영역 · 특수패 패널 간격 · 큰 선택 안내 알약 · 히든/스캔 버튼 확대

- 버전: `<title>히든맞고 v3.0.07</title>` / `.version` `v3.0.07 · 체험판` / eyebrow `HIDDEN MATGO v3.0.07 · CHARACTER SELECT`. CSS는 `<style>` 맨 끝 v3.0.07 `@media (orientation:landscape)` 블록, JS: `fitPlayerPopups()`(가로 분기 `--v307-safe-*`), `playParties()`/`clearParties()`(partyBanner top), `v3FitCardTiersNow()`(큰 알약 동안만 바닥패 높이 미세 축소), `chooseSpecialCapture()`(guide 토글 시 `scheduleCardFit()`).
- **원인**: v3.0.06 녹화(2340×1080)에서 ① `#overlay .fx-title`(히든 공개·MISSION!·흔들기 ×2·쪽!·준비! 등)과 `#fxLayer .fx-pop`(fxImpact가 같은 문구를 한 번 더 띄움)이 `top:calc(.56em+2px)` / `--v302-fx-top`(≈4px) ⇒ 상단 `#cpuEat`(13~57px)을 33~66px 덮었다. v302-go(고!)는 `top:22%`로 3~8px 겹침. `#partyBanner`는 `top:max(10px,env(safe-area-inset-top))`. ② `.profile-bonus`는 5해상도에서 `#youEat/#cpuEat`과 겹침 0이었지만(간격 46~136px) 공용 존 중앙에서 바닥패 카드 전부를 덮는 자리였고, `#specialPickGuide`('가져올 패 선택')는 높이 18.5px·글씨 11px, `#capturePrompt`는 22px로 v3.0.06 실기기에서 작게 보였다. ③ `#hide`/`#scan`은 `--p-btn` 37.1px(936×432)·33.5px(844×390)·31px(740×360).
- **수정 ①** (CSS v3.0.07 1번 + JS `fitPlayerPopups`): 가로 분기에서 `.shared` rect와 `#boardGuidance` top으로 안전 영역을 계산해 `.table`에 `--v307-safe-l/t/w/h/cx/cy` 설정(`safeBottom=guide.top-2`). `#overlay`(전 data-seat, `.v302-go` 포함)는 그 영역을 꽉 채우는 flex(align-items:center, justify-content:center, transform:none), `.fx-layer .fx-pop`(go-lv1~3 포함)는 `top:--v307-safe-cy; left:--v307-safe-cx`. 파티 배너는 `playParties()`에서 dialog[open] 없는 가로 연출이면 `banner.style.top = --v307-safe-t + 4px`(+ `clearParties()`에서 제거). 세로형/기존 좌표 규칙은 무변경(가로에서만 덮음).
- **수정 ②** (CSS v3.0.07 2~3번 + JS `v3FitCardTiersNow`/`chooseSpecialCapture`): `.profile-bonus`는 `top:var(--v307-safe-cy)`·`max-height:calc(var(--v307-safe-h) - 4px)`·`max-width:calc(var(--v307-safe-w) - 12px)`. `#specialPickGuide`/`#capturePrompt`가 보일 때만 `.board-with-special:has(...)`에 `--p-slot:clamp(42px,10.2cqh,48px)` + `padding-bottom:calc(var(--p-slot)+4px)` → 알약 높이 42.1(936×432)·40(844·915·740)·46(1280×720), 글씨 16.85/15.21/16.07/15/20px. `#specialPickGuide`: 노랑→금 그라데이션·흰 테두리·주황 링 그림자·`#specialPickSeconds` 빨간 원형 배지(흰 글씨)·알람시계 1.42em; `.urgent`는 분홍+붉은 그림자+`v31-num-pulse`. `#capturePrompt`: 40~46px, strong `clamp(12px,1.5cqw,18px)` `#A8410F`, options `clamp(10.5px,1.32cqw,15.5px)`(min-width:0+ellipsis는 아주 긴 옵션 문자열용), seconds 빨간 배지 `clamp(14px,3.4cqh,20px)`, padding 0 10px·gap 5px — 5해상도에서 '10월 단풍 · 띠 / 피' 기준 잘림 0(740·844·915·936·1280 실측). `가져올 패 선택` 중에는 중복인 `#phase`를 숨김(guide 중앙 정렬·잘림 0). `v3FitCardTiersNow()`: 큰 알약이 뜨면 `avail = shared.clientHeight - padTop - (slotBig+4)`, `cols=bn<=8?4:bn<=10?5:6`,`factor=rows+(rows-1)*.12`, `fitH=floor(avail/factor)`가 기본 높이보다 작을 때만 `--floor-h`를 낮춤(936: 62→60, 844: 56→51, 915: 59→54, 740: 52→48, 1280: 104→104 변화 0). `chooseSpecialCapture()`의 guide 표시/해제 시 `scheduleCardFit()`.
- **수정 ③** (CSS v3.0.07 4번): `#gameStage{--p-btn-act:clamp(42px,11.6cqh,68px)}`, `.actions{grid-template-columns:repeat(2,var(--p-btn-act)); grid-template-rows:var(--p-btn-act) var(--p-btn) var(--p-btn)}`, `#hide/#scan{width/height:var(--p-btn-act); padding-bottom:calc(var(--p-btn-act)*.085); border-width:2.4px; font-size:clamp(11px,3.05cqh,18px)}`, `::before{top:calc(var(--p-btn-act)*.075); width/height:calc(var(--p-btn-act)*.34)}`. 실측 50.1/45.2/47.8/42/68px(다른 버튼 대비 1.35×, 720은 1.31×), 라벨 13.18/11.9/12.57/11/18px, 아이콘↔라벨 간격 5.7~12px·라벨 잘림 0. 색·그라데이션 링·20% 무늬·비활성/활성 규칙(v3.0.06)은 그대로.
- **검증**(스크립트 `/workspace/tmp/v307/probe0.js`·`probe2.js`·`verify3.js`, 결과 `probe0.json`·`probe2.out`·`verify3.json`): `node --check` 인라인 스크립트 2개 통과. Playwright 5해상도(936×432·844×390·915×412·740×360·1280×720) — 자동 대국 1판씩 완주(result true, 366/336/307/298/347스텝), 콘솔·page 에러 0, 요청 실패 0, 매 프레임(rAF) 감시: 배너↔`#cpuEat` 겹침 **0.00px**(간격 30.9~140.4px), 배너↔`#youEat`·버튼·MISSION 0, `.profile-bonus`↔`#youEat/#cpuEat`/버튼/guide 0(간격 22.6~163.7px), `#specialPickGuide`↔`#youEat`/바닥패/패널 0, `#capturePrompt`↔`#youEat`/바닥패 0, 도크끼리·도크↔손패 0. 실제 대국 중 `가져올 패 선택` 발동(844×390, h40·7초)에서 자동 픽 성공. TTS 스파이: `voiceItem` 차단 키(`month-*`·`hit-*`·`drop-*`·`left`·`none`·`light/animal/ribbon/pi/double/wild`) **0건**, `playVoiceClip` src에 상세 낭독 음원 0건, `speechSynthesis.speak` 문구는 캐릭터 멘트·카운트다운 숫자만.
- 보존: v3.0.06 패 설명 TTS 제거·히든/스캔 버튼 색/링/무늬, v3.0.05 확정 룰 7종, v3.0.04 `resetTransientUi`, 세로형 CSS/DOM 무변경.

## v3.0.06 (2026-12-25) — 패 설명 TTS 제거 · 히든/스캔 버튼 개편(냉정 절충안)

- 버전: `<title>히든맞고 v3.0.06</title>` / `.version` `v3.0.06 · 체험판` / eyebrow `HIDDEN MATGO v3.0.06 · CHARACTER SELECT`. CSS는 `<style>` 맨 끝 `@media (orientation:landscape)` v3.0.06 블록(히든/스캔 버튼). JS: voiceItem/chooseSeptember/offerCupSwitch/bonusEffect/reveal/render.
- **패 설명 TTS 제거**: `revealVoiceKeys`·`announceReveal` 삭제(호출부 제거, `announceReveal`는 무음 no-op) → 히든 공개 때 `hit-mine/hit-other`·`month-0~11`·`light/animal/ribbon/pi/double/wild`·`drop-mine/drop-other`·`left`·`none`을 `assets/v0.1.30/voice/*.mp3`로 읽던 24종 상세 낭독이 재생되지 않는다. `captureKindVoice`·`specialCaptureVoices` 삭제(특수패로 빼앗은 패의 월·종류 낭독 제거, `bonusEffect`의 `specialClaim&&stolen` 대기 조건만 유지). `announceCupScore` 삭제(9월 열끗 점수 설명 TTS 2문장 제거; `#septemberDialog`/`#cupMoveDialog` 시각 팝업·7점 이상 총점 증가 룰·선택/전환·무제한 `editCup`은 그대로). `voiceItem()`에 `CARD_DETAIL_VOICE_RE=/^(?:month-\d+|hit-(?:mine|other)|drop-(?:mine|other)|left|none|light|animal|ribbon|pi|double|wild)$/` 가드 추가(다른 경로에서 들어와도 null). `voiceSource`의 detail 경로는 남아 있지만 호출자 없음.
- **유지된 TTS/음성**: `speak()` 이벤트(쪽·뻑·자뻑·따닥·판쓸·고·스톱·히든·히든 공개·스캔 성공/실패·폭탄·총통·흔들기·승리/패배·미션 보상·묻고 더블·`announceHiddenUse` '히든을 사용합니다.'·`queueScanResultIntro`), 7→1 카운트다운 숫자, 캐릭터 멘트(`charSay`). `speakText()`는 정의만 있고 호출자 없음(기존과 동일).
- **히든/스캔 버튼 CSS**: `#gameViewport #gameStage .bottom-band .actions button#hide/ #scan` — `background: linear-gradient(#181d28/#141923,#181d28/#141923) padding-box, linear-gradient(...) border-box` + `background-color` 동일값(실측용), `border:2px solid transparent!important`, 라벨 `font-size:clamp(9px,2.5cqh,15px)!important`, `text-shadow`, `isolation:isolate`. `::after`는 `z-index:-1` + `radial-gradient` 마스크로 가장자리만(가운데 단색 유지) 무지개(히든)/레이더 동심원+30° 스캔 빔(스캔) 20% 불투명도. `::before` 작은 아이콘(`--p-btn*.33`, top `.055`): 히든=무지개 `linearGradient` 눈 SVG, 스캔=동심원 2개·스캔 빔·중심점·빔 부채꼴 SVG. `:disabled`는 회색조 배경 `#1b212b`·글자 `#9fadbd`·`filter:saturate(.3)`·무늬 30%·아이콘 45%; `@media (hover:hover) and (pointer:fine)` 호버 `brightness(1.16)`; `:active` `brightness(1.22)`; 활성 `#hide.mode`/`#scan[aria-pressed="true"]`는 배경 `#242c3c`+흰/무지개 테두리+흰 링·발광(box-shadow). 스캔 선택 중 라벨은 `취소`(aria-label `스캔 취소`).
- **검증**: `node --check`(인라인 스크립트 2개) 통과. Playwright `v306_verify.js` 5해상도(844×390·780×360·915×412·932×430·1280×720) — 콘솔/page 에러 0·요청 실패 0·viol 0, 각 해상도 자동 대국 1판 완주(result true: 212/311/280/186/244스텝), 모든 해상도에서 히든·스캔 실제 사용(`tried {hide:true,scan:true}`). speechSynthesis.speak 스파이 로깅 7~16건/판 — 전부 캐릭터 멘트·`히든을 사용합니다.`·`묻고 더블! 다음 판으로 진행합니다.`·카운트다운 숫자 등 이벤트/탄성, 패 설명 낭독 패턴 0건. `assets/v0.1.30/voice/` 요청 0·detail MP3 재생 0. `voiceItem('month-5'/'drop-mine'/'hit-other'/'double'/'light'/'pi'/'ribbon'/'animal'/'wild', true)` 모두 null·`voiceQueue` 불변, 삭제 함수 4종 `undefined`. 버튼: 5해상도 × 비활성/가능/활성 모두 아이콘↔라벨 겹침 0px·글자 잘림 0px·버튼 내부(true)·원형 유지, 폰트 9/9.75/10.3/10.75/15px, 대비 히든 16.86:1·스캔 17.6:1·활성 14.0:1·비활성 7.07:1, 호버 `brightness(1.16)`. 회귀: 선공 8장+더미+알약 겹침 0·`openingOrderStatus` 정상·`#hiddenResults[hidden]` display none·`hiddenResults`/`.profile-bonus` ↔ `#youEat` 겹침 0px·표시 후 닫힘. `v306_cup_test.js`: 9월 열끗 `chooseSeptember`/`offerCupSwitch` 팝업 열림·점수 문구·전환 정상, 새 TTS는 카운트다운 `7`뿐(패 설명 0), 6점 이하 자동 animal, `editCup` 왕복 성공, FAILS 0.
- 원본 대비 보존: v3.0.05의 9월 열끗 7점+·돼지패 보류·올인!·총통 4배·피 이동 순서·42.png HD·resetTransientUi·특수패 배너 비중첩 등 코드 무변경.

## v3.0.05 (2026-12-23) — GPT v0.1.127~132 규칙 통합 · 9월 열끗 자동 안내 · 올인! · 총통 4배 · 특수패 배너 겹침

- 버전: `<title>히든맞고 v3.0.05</title>` / `.version` `v3.0.05 · 체험판` / eyebrow `HIDDEN MATGO v3.0.05 · CHARACTER SELECT`. CSS는 `<style>` 맨 끝 v3.0.05 블록(`#goDialog [value=stop].all-in`, `#stopAllIn`, `@media (orientation:landscape)` 배너 안전 위치). JS: announceCupScore/septemberScores/chooseSeptember/offerCupSwitch/settlePig/transferPi/transferCaptured/showScanResult/settlementQuote/finish/updateStopLimit/checkScore/shakeMultiplier/awardEffectLabel/showShakeCards/applyTurnShake/takeTurn/useHandBonus/begin/fitPlayerPopups/countdownVoiceTick.
- **9월 열끗 (`v0.1.131~132`)**: `septemberScores(owner,card,cards)`가 실제 `roundScore` 기준 `before/animal/double`을 계산. `chooseSeptember`: CPU는 `scores.double>scores.animal?'double':'animal'`; 플레이어는 `animalGain>0 && scores.animal>=7` 또는 `doubleGain>0 && scores.double>=7`일 때만 자동 선택 팝업(`#septemberScore`에 `열끗 7점 (+1점) · 쌍피 8점 (+2점)` 식 표시)+한국어 TTS, 아니면 자동 `animal`. `offerCupSwitch`: 현재 `animal`인 9월 패가 있을 때 `convertedPi>currentPi && gain>0 && after>=7`만 자동 팝업(문구 `쌍피로 옮기면 8점 (+1점)`), 기존 `cupOfferKey` 상태 중복 방지와 `cupAutoOfferedTurn` 턴당 1회 게이트 유지. `announceCupScore(text,kind)`: `pickKoVoice()`로 ko 음성 TTS(`{...voiceItem(kind,true,false),text,voice:koreanVoice,timeout:8000,cupScore:true,fallbackOnStall:true}`), 미지원 시 숫자 없는 기존 `animal/double` 녹음(`cupScore:true`)으로 폴백. `countdownVoiceTick`는 `activeVoiceItem?.cupScore`인 동안 숫자 카운트 발성만 양보(7초 타이머·0초 랜덤 선택은 그대로). 수동 전환(`editCup`·고/스톱 토글)은 무제한 유지. `transferCaptured`가 9월 패 이동 시 `cupOfferKey` 초기화. `takeTurn` 히든 경로(`owner===0&&!isLastTurn&&game.pending`)와 `useHandBonus` pending 경로에도 `offerCupSwitch()` 호출 추가. `begin`에서 9월 자동 처리 후 `cupAutoOfferedTurn` 세팅 유지.
- **돼지패 (`v0.1.127`)**: `settlePig`는 `game.ended` 가드 + `isPig=(!bonus&&month===6&&art===2)`. `game.ppeokGroups.has(6)` 또는 `board/you/cpu/pile`에 돼지패가 남아 있으면 지급 보류. `captured[owner]`에서 찾되 `pending.owner===owner && !pending.capturedBefore.includes(pig)`이면 아직 공개 전이므로 보류. 획득(회수) 후 첫 호출에서 1회만 지급(`pigAwarded`).
- **정산 한도 · 올인 (`v0.1.127`)**: `settlementQuote` — `winnerBalance/loserBalance` 양의 값, `payout=min(computed,winnerBalance,loserBalance)`, `winnerLimited/loserLimited`, `allIn=(loserBalance>0 && payout===loserBalance)`. `shake=fixedWin||winner===null?1:shakeMultiplier(winner)`. `finish` 코인 정산 줄 — `양쪽 잔액 한도/내 보유 코인 한도/상대 잔액 한도` + `· 올인`, 또는 `상대 잔액 전액 정산 · 올인`. `updateStopLimit(quote)`가 스톱 버튼 `.all-in` + `#stopAllIn` 배지(황금 파스텔) + `#stopLimit` 문구(`상대 코인 전액 획득! 더 고할 필요 없어요.`) 갱신; 상대 잔액 전액 획득 가능할 때만(내 잔액 제한만 걸리면 미표시).
- **초기 손패 총통 4배 (`v0.1.127`)**: `game.openingHandTong=[game.you,game.cpu].map(hand=>new Set(openingTableTongCards(hand).map(c=>c.month)))`, `game.openingTongShaken=[new Set(),new Set()]`, `game.cpuDoubleShake` 추가. `begin`의 `fourMonth`는 `game.openingHandTong[0]` 첫 값. `applyTurnShake(owner,card,sameMonth,bomb,hidden)`로 통합 — 총통 첫 장 버림 시 `openingTongShaken[owner].add(month)`+`shaken/cpuShaken=true`+`showShakeCards(...,'총통 자동 흔들기 ×2')`(CPU 히든은 비밀 흔들기). 이후 같은 달 폭탄 시 `openingDouble`이면 `doubleShake/cpuDoubleShake=true`(+기존 `fourCombo` 4장 흔들기 경로 유지) → `shakeMultiplier(owner=0)`가 플레이어 `doubleShake/shaken`, CPU `cpuDoubleShake/cpuShaken`을 각각 4/2/1로 반환. `awardEffectLabel`·`settlementQuote`도 `shakeMultiplier(owner)`. `fourDialog` 안내 문구 갱신.
- **피 이동 (`v0.1.128`)**: `transferPi(from,to,pending,foundCard)` — `eligible`에서 `piValue` 최소값 우선, 같으면 `foundCard` 대신 별도 패를 우선하는 reduce. 찾은 패를 제외하지 않음. `showScanResult`: `result.hit && selected===result.transferred`이면 `[['찾은 패 = 내가/상대가 받은 피',[selected]]]` 한 패널만 표시.
- **11월 오동 쌍피 (`v0.1.130`)**: `piValue`의 `(card.month===10&&card.art===2)`는 이미 올바름(42.png). HD `assets/v3.0.00/cards/42.png`가 노란 하단 구본이어서 `tmp/hidden-matgo-v01132/assets/v0.1.130/cards/42.png`(하단 진홍)를 240×390 LANCZOS + UnsharpMask(r2,80%,th1)×2(전·후) + Color1.20/Contrast1.10/Brightness1.05로 업스케일해 교체(기존 48장 레시피와 오차 평균 0.62). 하단 픽셀 평균 (207,17,22) 붉은색.
- **특수패 배너 겹침**: `#youSeatEffects`가 `position:fixed; inset:0`이고 `.seat-effects .profile-bonus/#hiddenResults`가 `top:46%` 중앙 배치라 844×390 등에서 `#youEat` 띠 상단을 덮던 문제 → `fitPlayerPopups()` 가로 분기에서 `.shared` rect 중앙을 `--v305-safe-cy`, 높이-6px를 `--v305-safe-maxh`로 `.table`에 설정, v3.0.05 CSS에서 배너 `top:var(--v305-safe-cy)!important; max-height:var(--v305-safe-maxh)!important; transform:translate(-50%,-50%)!important`. 5해상도 실측 `.profile-bonus`/`#hiddenResults` ↔ `#youEat` 겹침 0px(위 여유 44~138px), 화면 내.
- **게임 방법**: 9월 열끗 칩 `열끗 ↔ 쌍피 무제한 · 총점 증가·7점 이상 자동 안내`.
- 검증(스크립트 `/workspace/tmp/pw/v305_features.js`, 결과 `v305_features.out`, JSON·스크린샷 `/workspace/tmp/hidden-matgo-v3-shots/v305/`): 5해상도(844×390·780×360·915×412·1280×720·1280×590) — 9월 6점 이하 자동 animal(팝업 0·음성 0), 7점 이상 총점 증가 시 팝업+`열끗 7점 (+1점) · 쌍피 8점 (+2점)`+TTS 문장(ko-KR 음성, `double.mp3` 폴백) 확인, 전환 팝업 `현재 7점 · 쌍피로 옮기면 8점 (+1점)`+`쌍피로 옮기면 1점 추가되어, 총 8점이 됩니다.`, 5점 이하 미오픈, 수동 `editCup` 왕복, 돼지패 뻑 보류→회수 1회 지급, 올인 견적(7점×10,000=70,000 → 잔액 50,000 `allIn`)·배지 노출/내 잔액 한도(2,000) 미표시, `finish` 실제 지급 +50,000·`상대 잔액 한도 · 올인`, 피 이동 `1피→쌍피→3피`·스캔 찾은 패 우선/중복 패널 제거, 총통 자동 흔들기→폭탄 4배(플레이어·CPU, `흔들기` 4배 인자), 42.png 붉은 하단. 회귀: `v304_autoplay.js` 5해상도 resultReached·errs0·failed0·viol0, `v304_verify_a.js` 5해상도 FAILS0(팝업 잔류 0·클릭 8/8·알약 겹침 0·`취소`), 390×844 `#rotateOverlay`.

## v3.0.04 (2026-12-23) — 히든 공개 팝업 잔류(치명) · 원형 버튼 겹침 · 선공 결정 문구 · 전 화면 점검

- 버전: `<title>히든맞고 v3.0.04</title>` / `.version` `v3.0.04 · 체험판` / eyebrow `HIDDEN MATGO v3.0.04 · CHARACTER SELECT`. 변경은 `<style>` 맨 끝 `@media (orientation:landscape)` v3.0.04 블록 + JS(showCardResult/reveal/begin/decideOpeningOrder/startMatch/startMatchAfterChar/settingsButton/dismissTransientPopups/resetTransientUi).
- **치명 버그 근본 원인**: v3.0.03 파스텔 블록 `#gameViewport #gameStage .seat-effects #hiddenResults{...display:grid!important;...}` 가 `#hiddenResults[hidden]{display:none}` 을 특이도·`!important` 로 눌러, 한 번 `showCardResult()` 가 `#hiddenResults` 를 `.seat-effects` 로 옮긴 뒤로는 `hidden` 이어도 `display:grid` 로 계속 그려짐. → `나리 · 히든 공개` 팝업이 닫히지 않고 다음 판 `선공 결정` 위에 남아 8장·더미를 가림.
- **수정 1(근본·CSS)**: `#gameViewport #gameStage .seat-effects #hiddenResults[hidden], #youSeatEffects..., #cpuSeatEffects...{display:none!important;visibility:hidden!important}` 를 파스텔 규칙 바로 뒤에 추가, 파스텔 규칙에 `pointer-events:none!important`.
- **수정 2(JS 이중 안전장치)**:
  - `showCardResult()`: `!game || game.ended || openingOrder 표시 중` 이면 결과 팝업을 절대 띄우지 않고 숨김; `cardResultSeq` 토큰으로 오래된 호출이 새 팝업을 닫지 못하게; 종료 시 `hidden=true` + `replaceChildren()`.
  - `reveal()`: 시작 시 `game.ended` / 선공 결정 중 가드, `const g=game` 캡처 후 각 `await` 뒤 `game!==g||g.ended` 면 중단(이전 판 비동기 연속이 새 판을 건드리지 않게).
  - `resetTransientUi()` 신설: `dismissTransientPopups()` + overlay hidden/클래스 초기화 + hiddenResults hidden·비움 + `.reveal-cards/.profile-bonus/.batoo-layer/.scan-radar/.gold-sweep/.hidden-fog` 제거 + `revealed-hidden/hidden-ghost` 해제. 호출 위치: `begin()` 진입, `decideOpeningOrder()` 진입, `startMatch()`, `startMatchAfterChar()`, `settingsButton` onclick.
  - `dismissTransientPopups()`: hiddenResults `replaceChildren()` 추가.
- **수정 3(우측 원형 도크 버튼 겹침)**: 선공 결정 중 `#start` 라벨이 `'선공 선택\n취소'` 두 줄 + v0.1.119 pick-cancel CSS(13.5px)가 원형 버튼(31~58px)을 넘어 아이콘과 겹침 → 라벨을 한 줄 `취소`(aria-label `선공 선택 취소`)로 변경, `'선공 결정\n중'`→`'준비 중'`. CSS: 도크 버튼 `padding-bottom:calc(var(--p-btn)*.12)`, `::before`(아이콘) `top:7%·width/height:38%`, 라벨 `font-size:clamp(6px,.72cqw,10px)·white-space:nowrap·letter-spacing:-.06em`. 5해상도×전 상태(한 판 시작/다시 시작/취소/소리 켜짐·꺼짐/설정/스캔/히든) 아이콘↔글씨 겹침 0px·글씨 잘림 0px(autoplay 매 스텝 실측 max 0).
- **수정 4(선공 결정 안내 문구)**: v3.0.03 `#openingOrder{grid-template-rows:minmax(0,1fr) auto}` 에서 DOM 순서상 `#openingOrderStatus` 가 1fr 행을 차지 → 1280×720에서 285×132px 타원이 되어 글자 상·하 잘림(1280×590은 62px). → `grid-template-rows:auto minmax(0,1fr)!important;align-items:center!important;row-gap:2px!important` + status `padding:2px 12px`. 실측 알약 높이 19.8~23.6px, scroll==client, 카드/더미와 겹침 0px(5해상도).
- **수정 5(팝업 '없음' 대비)**: `.hidden-result-cards` 글쓰기 색이 옅은 민트(#c5ffe8)로 흰 배경에 묻힘 → `color:#1F4A39!important`(마지막 칸 `#8A4A06`), `font-size:clamp(12px,1.4cqw,15px)`, `font-weight:900`, `min-height:clamp(24px,5.2cqh,44px)` 가운데 정렬.
- 검증: 실제 재현 시나리오(히든 공개 발생 → 결과 → 다음 판/그만치기 → 다시 시작 → 대국 설정(10만·계속) → 대국 시작 → 선공 결정) 5해상도 전부: 팝업 잔류 0(attr hidden·display none), 8장 elementFromPoint 클릭 가능 8/8, 안내 알약↔카드 겹침 0, 재시작 후 딜링·플레이 정상, 히든 공개 팝업 최장 노출 2.1~2.2초(고정 잔류 0). 자동 대국 5해상도(844×390·780×360·915×412·1280×720·1280×590) resultReached·에러 0·실패 요청 0·위반 0, dock overlap/clip 0, 390×844 `#rotateOverlay`. 모달 잔류 측정(설정·게임 방법·연승·캐릭터·계정·바닥패 확대·대국 설정 취소·먹은 패·결과) 전부 0건.
- 스크립트: `/workspace/tmp/pw/v304_verify_a.js`(재현 시나리오), `v304_autoplay.js`(5해상도 자동 대국), `v304_screens.js`(화면 캡처·모달 잔류), `v304_dock_probe.js`/`v304_opening_shot.js`(버튼·선공 결정 실측), 스크린샷 `/workspace/tmp/hidden-matgo-v3-shots/v304/`.


## v3.0.03 (2026-12-23) — 신맞고 규격·화투패 고정·직접 뺏기·캐릭터 스크롤

- 버전: `<title>히든맞고 v3.0.03</title>` / `.version` `v3.0.03 · 체험판` / eyebrow `HIDDEN MATGO v3.0.03 · CHARACTER SELECT`. CSS는 `<style>` 맨 끝 `@media (orientation:landscape)` v3.0.03 블록 한 곳에 추가(세로형 무변경).
- **화투패 클린화**: 가로형 `.table .card.front/.back` 및 `dialog .card.front` — `border:0; border-radius:4px; padding:0`, 두께 그림자 제거(옅은 1px 그림자만). 상태 표시(scan-choice/capture-choice/revealed-hidden/secret/matchable)는 border 대신 `box-shadow` 빛 링. 월 라벨 `>small`은 하단 왼쪽 아주 작게(6~9px, container `cqw`), `×2` 피 배지도 같은 크기.
- **바닥패 고정 크기**: `v3FitCardTiersNow()`가 `innerHeight*.144`(≤104px)·`innerWidth*.085` 기준으로 `--floor-h/--floor-w`(px)를 `.table`에 설정. `#board`는 `grid-template-columns:repeat(var(--floor-cols,4),var(--floor-w))` + `grid-auto-rows:var(--floor-h)` + `column-gap:.45w/row-gap:.12h`. `render()`가 BoardNode 수에 따라 `--floor-cols` 4/5/6 설정(8장 이하 4열, 9~10장 5열, 11장+ 6열). 실측 844×390 34×56, 780×360 32×52, 915×412 36×59, 1280×720 64×104, 1280×590 52×85 — 2/4/8/10/12장 모두 0px 변동.
- **먹은 패 띠**: `scheduleCardFit`/`fitCardLayout`의 가로형 `--fit-taken-card` 동적 fitCards 제거 → `v3FitCardTiersNow`가 띠 높이-5px 기준으로 고정 px. `.capture` 폭 `floor-w*14` 중앙, `h3`·`.capture-badges`·`.capture-head` `display:none`, `.capture-pile>.card:not(:first-child){margin-left:-50%}`, 그룹 간 `0.5w+5px`.
- **격자**: `--p-pad:12~16px`(프레임 9px 안쪽), `--p-left:clamp(54px,5.4cqw,84px)`, `--p-side:clamp(90px,11.4cqw,170px)`, `--p-strip/--p-top/--p-bot:clamp(40px,10.8cqh,68px)`, `--p-slot:clamp(22px,5cqh,34px)`, `--p-handrow` +6px. `.player-profile` 외곽 border 제거·여유 패딩 → 프레임 겹침 0(844 clearance 3px, 1280 6.8px).
- **공용 구역**: `.shared` 폭 `min(100%, floor-w*9+24px)` 중앙 정렬, `.board-with-special` 2열(`draw board`)+1행, padding-bottom `--p-slot+4px`. `#drawPile` 높이 `floor-h*1.34`. `#boardGuidance`/`#promptSlot`은 `position:absolute;bottom:2px` 고정 슬롯(그리드 흐름에서 제외 — 팝업이 컬럼 폭을 밀지 않음) → 캡처 프롬프트 표시 전/후 `#board`·바닥패 rect 변화 0.0px.
- **먹기 2장 겹침**: `.placement-target{overflow:visible;position:relative}`, `.stack-play`는 절대 배치 `width/height:100%`, `translateX(-50%)`, `.stack-up{top:-22%}`/`.stack-down{top:+22%}`. `.discard-play`·`.scan-empty`는 `#board` 절대 배치(그리드 칸 미차지 → 9~10장 ppeok 시 3열로 밀리지 않음).
- **선공 결정**: `decideOpeningOrder()` 8장(뒤집힘) + 가운데 `.opening-deck`(3장 3D). 각 카드에 inline `gridColumn/gridRow`(좌측 2×2 = 열1·2, 더미 = 열3, 우측 2×2 = 열4·5). `#openingOrder` 투명 배경 그리드(1fr + 상태 알약), `.opening-head` 숨김. 상태 문구 '선공 결정 · 덮인 패 8장 중 한 장을 고르세요.' → 월 라벨·`OO님 先` 섬광 → begin() 1.2초 딜링. `fitOpeningCards()` 가로분기는 인라인 스타일 정리만.
- **히든/스캔 결과 팝업**: `#hiddenResults` 파스텔 그라디언트(`#FFFDF2→#E4FAEE`)+`#7FCBAA` 테두리, `.hidden-result` 흰 카드/`.hidden-result:last-child` 크림, `.hidden-owner` 13~20px 짙은 초록(`#1F4A39`), `strong` 12~16px, 카드 `clamp(34px,9cqh,62px)` 무테두리.
- **직접 뺏기**: `chooseSpecialCapture()`에서 `#stealDialog.showModal()`·`renderStealDialog`·`fitStealDialog` 호출 제거. `#cpuEat.classList.add('steal-active')` → 띠 금색 펄스 + `.special-pick-card`만 반짝 링/밝기, 나머지는 흐림. 7초 타이머·`specialPickSeconds`·`#specialPickGuide`(고정 슬롯)·`pick.press` 유예·시간 초과 무작위 자동 선택·반환 `{card,automatic}`·`transferCaptured`/`queueStealFlight` 그대로. 실측: 팝업 open 0회, 7002ms 자동 선택 자동=true.
- **캐릭터 선택 스크롤**: 가로형 `.char-grid` 5열 고정, `grid-auto-rows:max-content`, `overflow-y:auto;-webkit-overflow-scrolling:touch;touch-action:pan-y`, `.char-card img{aspect-ratio:1;height:auto}`. 844×390·780×360·915×412·1280×590에서 스크롤 끝까지 내려 마지막 카드(만복) 확인, 1280×720은 10명 모두 표시.
- 검증: 자동 대국 5해상도(844×390·780×360·915×412·1280×720·1280×590) resultReached·콘솔 에러 0·요청 실패 0·위반 0, 390×844 `#rotateOverlay`. 844/1280에서 프롬프트 표시 전후 바닥판 rect 0.0px, 2장 겹침 미리보기 잘림 0(ancestor overflow 없음, viewport 내).

# Hidden Matgo (히든 맞고) v3.0.02 작업 메모

## v3.0.02 (2026-12-23) — 신맞고 스피드 TOP 8 + `히든!` 겹침 수정 통합

- 버전: `<title>히든맞고 v3.0.02</title>` / `.version` `v3.0.02 · 체험판` / eyebrow `HIDDEN MATGO v3.0.02 · CHARACTER SELECT`.
- **손패 10칸 고정 슬롯 + 고스트 슬롯**: 가로형 `#hand`를 `display:grid;grid-template-columns:repeat(10,var(--fit-hand-card))`로 바꾸고, `render()`가 `game.handSlots[10]`(카드 키/`blank:n`/null)로 자리를 유지한다. 낸 자리는 `.hand-slot.ghost-slot`(옅은 파스텔 백무늬 + H)로 남고 남은 카드 X좌표는 이동하지 않는다(실측 0px). 게임이 없을 때(딜 전)도 고스트 10칸. 세로형(`portraitStageMQ`)은 기존 flex 렌더 그대로.
- **먹은 패 띠 배지**: 가로형 캡처 그룹에 `.capture-badges` — 피 `N/10` 진행 + `N점`, 광 `n/3` 또는 `N점`, 십/띠 `n/5` 또는 `N점` + `고도리/홍단/초단/청단 N점`(`scoringParts` 재사용). 썸네일 겹침 `-.24`(기존 `-.15`). 총점은 기존 계정 아래 점수 스택 그대로.
- **`N고` 타이포 3단계**: `playEffect('go')`가 `overlay.dataset.goLevel`·`v302-go`·`go-lv1/2/3`을 붙이고 `.fx-title`을 `fx-go-num`(1/2/3)+`fx-go-char`(고!) 2박자로 분리(자식은 opacity만 애니메이션 — transform 애니메이션은 background-clip:text 렌더를 깨뜨림). 크기 `clamp(54px,16.4cqh,126px)`→`20cqh/150`→`25cqh/190`, 색 골드→코랄→핑크-골드, 3고+는 `.v302-go-swirl` 소용돌이 + `.v302-go-star` 별 14개. 고 효과는 `top:22%` 중앙, 잔상 `::after` 스침. `fxPop`도 `go-lv*` 클래스·같은 크기/위치.
- **승리 결과 한 방 연출**: `#resultHero`(승리 리본 `승` + 월계수 2 + `.hero-rays` 방사 광선 + 큰 코인 `#resultBigCoins` 카운트업 760ms + `#resultGoRibbon` `N고 N배`)를 승리 시 `.result-heading` 대신 표시(`finish()`). 패배/나가리는 기존 파스텔 그대로. `👉 다음 판` 버튼 유지.
- **피박/광박 스티키 3D 배지**: `render()`→`renderPenaltyBadges()`·`livePenaltyRisk()`. 한쪽이 `roundScore>=7||go>0`이고 상대 피<6이면 피박, 내 광 점수 있고 상대 광이 없으면 광박 — 조건이 사라지면 제거. 상대가 위험(내가 이기면 ×2)이면 `#cpuPenalties`, 내가 위험이면 `#youPenalties`(계정 카드 우상단, `.penalty-badge` 파스텔 3D).
- **딜링 1.2초 + 선공 공개**: `begin()`에서 `v302DealSequence()`(보드 8장 더미→자리 비행·플립, 손패 10장 아래에서 등장, `waitPresentation(1200)` — 터치로 스킵, 실측 300ms 터치→313ms 해제). `decideOpeningOrder()`: 공개 카드에 `.opening-month-tag`(오렌지=내 패/파랑=상대 패) 말풍선, `#openingOrder`에 `.opening-first-flash`(“OO님 先” 방사 섬광).
- **바닥패 배치**: `#board`를 flex-wrap 4열 + `column-gap:calc((100% - 4*var(--fit-board-card))/3.5)`로 .shared 폭을 가득 채움. `--p-top` 10.2cqh·`--p-bot` 9.4cqh·`--p-pad .8cqh`·`--p-gap .8cqh`·handrow `+10px`, drawPile 열 `calc(card*1.32+10px)`로 축소. 실측 바닥패 오른쪽 여백: 1280×590 300→51px, 1280×720 215→39px, 844×390 207→35px, 915×412 228→38px, 780×360 194→33px. 바닥패 크기 64→70 / 93→102 / 39→43 / 41→45 / 35→37.
- **손패 힌트 탭 + 바닥패 확대**: `.card.matchable::before` 파란 삼각 탭(`guaranteed`는 민트), 매칭 카드는 `overflow:visible`(탭이 카드 밖 -7px). `.info-actions`에 `#boardZoomButton`(🔍) → `#boardZoomDialog`(바닥패 4열 크게 보기). 자동치기는 안정성 위해 미구현.
- **대형 글씨 안전 존**: 가로형 `#youSeatEffects`를 전 화면(inset 0) 블록으로 바꾸고 `#overlay`는 `top:calc(var(--p-pad)*.5 + 2px)`·`align-items:flex-start`로 상단 고정, `.fx-pop`도 `top:calc(.56em + 2px)`. `#overlay[hidden]{display:none!important}` 추가(이전엔 hidden이어도 표시되는 캐스케이드 문제 있었음). `fx-xs`/`.fx-pop.neon` 기본 `clamp(44px,12cqh,96px)`로 바닥패를 가리지 않음(실측 히든!↔prompt 겹침 0). 가로형 대형 팝업 표시시간 `min(display, go?950:850)ms`, `pointer-events:none!important`. `#hiddenResults/.profile-bonus`는 46% 중앙 absolute.
- 검증: 자동 대국 완주 5해상도(844×390·780×360·915×412·1280×720·1280×590) `resultReached`·콘솔 에러 0·요청 실패 0·겹침 0, 390×844 `#rotateOverlay` 표시. 힌트 탭·고스트 0px·배지·결과 히어로·돋보기 팝업 실측.

## v3.0.01 (2026-12-23) — 가로 고정 · 전체화면 · 파스텔 캐주얼 리디자인

- 버전: `<title>히든맞고 v3.0.01</title>` / `.version` `v3.0.01 · 체험판` / eyebrow `HIDDEN MATGO v3.0.01 · CHARACTER SELECT`. manifest `display: standalone`, `orientation: landscape`, 테마 `#8FE3B2`. viewport `viewport-fit=cover`.
- **세로(portrait)는 `#rotateOverlay`만 표시**(가로로 돌려 주세요 안내, z 99999, `@media (orientation:portrait)`). 게임판 CSS는 가로형 `@media (orientation:landscape)` 블록이 전담(구 v3.0.00 가로 블록 2개는 v3.0.01 블록으로 교체). 첫 사용자 터치 때 `requestFullscreen`·`screen.orientation.lock('landscape')` 무음 시도(`v301TryLandscapeFullscreen`), 실패는 무시. 전체화면 토글은 우상단 원형 아이콘(`#fullscreenButton` ⛶).
- **격자**: `.table` = 3열(`--p-left` 계정 열 | `1fr` | `--p-side` 미션·도크 열) × 4행(`--p-top`, `1fr`, `--p-bot`, `--p-handrow`), areas `"cpu cpuEat info" "cpu shared mission" "you youEat dock" "you hand dock"`. `.top-band/.arena/.bottom-band`는 같은 격자의 오버레이 그리드(`position:static!important;align-self:stretch!important`).
- **계정**: 원형 얼굴 + 닉네임만. 전적·은행·레벨 등은 가로형에서 숨김. `#cpuChips/#youChips`에 점수(`b`, >0만)·`고`(`.go-count-badge`)·`뻑`(`.ppeok-count`)이 조건부 세로 3줄 알약 스택으로 표시(`render()`가 `#cpuScoreBadge/#youScoreBadge`를 가로형에서 칩 호스트로 이동, `updateScoreBadges`가 점수 0이면 `b.hidden`).
- **공용 구역 `.shared`**: `.board-with-special` 그리드 `"draw board" "guide guide" "prompt prompt"`.
  - 좌측 존 `#drawPile`(3D 두께 더미, `#deckCount` 삭제) / 우측 존 `#board` = CSS Grid 4열(`repeat(4,var(--fit-board-card))`).
  - `#boardGuidance`=진행 한 줄 전용 슬롯(알약, 내용 없으면 `visibility:hidden`), `#promptSlot`=선택 안내 전용 슬롯(`#capturePrompt`를 `#boardGuidance` 밖으로 분리). `capturePrompt`가 뜨면 그동안 `#boardGuidance`는 표시하지 않아 바닥패가 커진다.
  - `#openingOrder`(선공 뽑기)는 `.shared` 위 절대 오버레이, 밝은 파스텔.
- **카드 크기**: `v3FitCardTiersNow()`가 가로형에서 컨테이너 실제 크기로 손패(10장 기준, 최대 130px)·바닥패(4×2, 최대 124px)를 직접 계산해 `--fit-hand-card/--fit-board-card` 설정(JS 이진 탐색·미리보기 예외 제거). 먹은 패는 `fitCards(...,'--fit-taken-card',47)`(47px에서 시작해 줄임). 측정: 1280×720 손패 94×153·바닥패 93×151·더미 100×163 (v3.0.00 89×145·58×95·58×95), 844×390 손패 62×101·바닥패 39~42×63~68·더미 42×68 (47×77·30×49·30×49).
- **메뉴 도크**(우하단 `.actions`): 2열×3행 원형 그래픽 버튼 — `스캔`(돋보기)·`히든`(눈)·`다시 시작`(새로고침, 2칸 스팬)·`소리 켜짐`(스피커)·`설정`(톱니). 아이콘은 `button::before` data-URI SVG. `#rulesButton/#characterButton/#fullscreenButton`은 `.info-actions`로 우상단 작은 원형 아이콘.
- **알람시계 카운트다운**: `.alarm-clock` SVG(알람맞고 빨간 초침)를 `v301InjectAlarmClocks()`가 모든 `dialog .choice-timer`, `.steal-timer`, `#specialPickGuide`, `#capturePrompt`에 주입. `choiceCountdown()`이 `.urgent`(3초 이하) 토글 → `v31-alarm-shake .42s` 흔들림, 숫자는 `#FF2D20` 빨간색. 음성 카운트다운(`7…1`)·0초 자동 선택 로직 유지.
- **안내 최소화(#11)**: `message()/phase()` → `v301ShortGuide/v301ShortPhase` (긴 설명 제거, 행동 유도만 `낼 패를 고르세요`·`먹을 패를 고르세요`·`스캔할 패를 고르세요`·`숨길 패를 고르세요`·`가져올 패를 고르세요`). `playEffect`의 대형 타이틀은 `v301ShortFxLabel`로 한 단어(`고!`·`스톱!`·`뻑!`·`따닥!`·`쪽!`·`폭탄!`·`히든!`·`히든 공개!`·`스캔 성공!`·`MISSION!`·`보너스!`·`더블!`), 음성 판정·TTS·대사는 원래 `label` 그대로 사용. 캐릭터 말풍선(`.char-bubble`)은 가로형에서 숨김(음성만). `fxPop` 코인 문구는 `황금패!/돼지패!`. 히든 무장 안내·선택 팝업(고/스톱·총통·흔들기·9월·먹을 패·가져오기·쓰리뻑·결과)은 유지.
- **파스텔 캐주얼(#12)**: 모든 `dialog` 공통 파스텔(크림 `#FFF9EE`, 민트 버튼, 골드/코랄/라벤더 포인트, 라운드 24~32px) + 팝업별 세부(goDialog·four·shake·september·cup·threePpeok·steal·eat·settings·matchSetup·account). 결과창 `#resultDialog`은 크림·민트 배경, 리본 제목, 큰 점수/코인 색상 구분, 점선 카드, `👉` 손가락 바운스 `#resultNext`. `#rulesDialog`는 6개 핵심 칩(히든·스캔·무지개·스페셜·9월·히든 보너스 +1피·쓰리뻑 7점), `#streakGuide`는 표 대신 파스텔 칩(`v301-chips`), 캐릭터 선택(`.char-select`)도 파스텔 카드. 짧은 가로 화면(`max-height:480px`)용 팝업 컴팩트 규칙 포함.
- **주의**: `portraitStageMQ`는 `render()` 등 초기 호출에서 TDZ가 나므로 `matchMedia(...)` 인라인 사용. 미리보기(`.stack-play/.discard-play`) 포함해 `#board.children.length`로 행 수를 센다(겹침 0).
- 검증: Playwright 자동 대국 완주(844×390·780×360·915×412·1280×720·1280×590) 겹침·잘림·긴 팝업 0, 콘솔 에러 0. 390×844에서 `#rotateOverlay` 표시.

## v3.0.00 (2026-12-23) — 가로형 4단 미니멀 리마스터 1단계

- 출발점: `tmp/hidden-matgo-v040-unified`(v0.4.0 통합본 = v0.3.9 세로형 + v0.1.126 가로형)을 `tmp/hidden-matgo-v3/`에 복사해 새 리포 `ideamank/hidden-matgo-v3`로 배포. 기존 `ideamank/hidden-matgo-test` · `v040-unified` 원본은 백업으로 그대로 둔다.
- 버전: `<title>히든맞고 v3.0.00</title>` / `.version` `v3.0.00 · 체험판` / eyebrow `HIDDEN MATGO v3.0.00 · CHARACTER SELECT`.
- **가로형 4단 미니멀 레이아웃** (`@media (min-width:850px), (orientation:landscape)` 블록, `v3-landscape.css` 36KB):
  - `.table` = 3열×4행: `--v3-cols: idw minmax(0,1fr) sidew` / `--v3-rows: strip minmax(0,1fr) strip handrow`.
  - ① 맨 위 띠: `#cpuProfile`(작은 원형 얼굴 + 바로 밑 닉네임 `.who strong`) + `#cpuEat`(점수 배지 `#cpuScoreBadge` + 광·십·띠·피 가로 띠) + `#cpuLine`(점당/판수 칩) + `#gameInfo .version`(우상단).
  - ② 중앙: `.arena .shared` (cols 1–2) = `#board` 4+4 두 줄(가운데 줄 간격에 `#drawPile` 중앙 더미, `#deckCount`는 더미 위 배지) + `#boardGuidance`(얇은 한 줄) + `#openingOrder`. 右 `#missionBox`(col 3).
  - ③ `#youEat` 가로 띠 + `#youLine #round`(턴 칩) + `#youProfile`(얼굴+닉네임).
  - ④ `#hand` 10장 일자(최대 크기) + 우측 미니 버튼 `.actions`(스캔·히든·다시 시작) / `.info-actions`(소리·설정). `#rulesButton/#characterButton/#fullscreenButton`은 가로형에서 숨김.
  - `#cpu`(상대 손패)·`.cpu-seat`는 가로형에서 `display:none`.
- **손패/바닥 위계**: `--v3-hand: clamp(30px,min(12.6cqh,8.4cqw),122px)`, `--v3-board: clamp(26px,min(8.2cqh,5.4cqw),82px)` (실측 1280×720: 89.5×145.4 = 20.2%h / 58.2×94.6 = 비율 1.54). JS `v3FitCardTiers()`가 `--fit-hand-card`(max 124)·`--fit-board-card`(max 84)를 따로 계산(애니메이션 중 축소 고정 방지용 170ms/620ms 재계산 포함).
- **펠트**: `.table` 기본 배경 `radial-gradient(ellipse at 50% 34%,#57c874,#44b462 34%,#3a9f5a 60%,#329356 84%,#2b7f4c)` + 따뜻한 원목 테두리(가로형 3px `#7c4f25` + inset 금빛). 세로형은 1px 테두리 유지(기하 동일). `.shared`는 밝은 반투명 그라디언트.
- **화투패 HD**: 원본 `assets/v0.1.89/cards/*.png`는 **80×130px**. `assets/v3.0.00/cards/`에 240×390(3×) LANCZOS 업스케일 + UnsharpMask 2회 + Color 1.20/Contrast 1.10/Brightness 1.05 보정본 48장 생성. 프리로드 script · `cardArtURL` · `CARD_ART_BASE` 세 곳을 새 경로로 변경. 카드 CSS(가로형): 3px `#b02f22` 테두리 · radius 8~9px · `#fff9e6` 바탕 · 12px 월 라벨.
- **대형 타이포**: `playEffect`가 overlay에 `fx-xs/sm/md/lg`(글자 수) + `ev-*`(사건 색) 클래스를 붙이고, `fxImpact/legacyComboFx/v28GoCall`의 fxPop에도 `ev-*` 클래스. 가로형 `.fx-title`/`.fx-pop`은 그라디언트 텍스트(`background-clip:text`) + 8방향 `drop-shadow` 외곽선 + 글로우, `v3-ev-pop .25s` + `v3-ev-jolt .34s`. `fxPop` 좌표는 `--fx-x/--fx-y` 변수 → 가로형은 `top:34%` 중앙. fx-title·팝업 존(`#youSeatEffects`)은 `position:fixed`(main 기준) `top:52%`. `fxHomeSeat(owner)`로 가로형은 상대 이벤트도 youSeatEffects에 표시.
- **최소 글씨 12px**: 가로형 미디어 블록 안에서 12px 강제(월 라벨·각 배지·버튼·칩·`.mission-check` 등). 세로형은 v0.3.9 폰트 그대로(안전 유지).
- **군더더기 정리**: 빈 먹은 패 그룹(`is-empty`), `#cpuEat/#youEat`의 4행 `광0 십0 띠0 피0`은 1줄 띠 + 0은 숨김, 가로형에서 상대 손패·좌/우 레일·게임명 h1 제거. `#youCharName`은 가로형에서 `data-name`(캐릭터 닉네임)만 `::before`로 표시.
- **세로형(v0.3.9)**: 구조/CSS 변경 없음. 펠트 배경색·`.shared` 배경·HD 카드 이미지·fxPop 좌표 변수만 공유. `board-single`/`is-empty` 클래스는 세로형 CSS에 영향 없음.



---

## (이하 v0.4.0 통합본 작업 메모 — 원본 기록)

# Hidden Matgo (히든 맞고) v0.4.0 통합본 작업 메모 — 단일 기준(SSOT)

- 진입점: `index.html` 단일 파일(HTML/CSS/JS 내장), 자산은 `assets/`. (`manifest.json` PWA 메타 포함)
- 이 폴더는 〈히든 맞고〉의 **단일 기준(SSOT) 통합본**이다. 앞으로의 수정·버전업은 모두 이 통합본에서 시작한다.
  - **폰 세로형** = v0.3.9 최신 룰·연출·10인 캐릭터(우리 작업분) 그대로.
  - **PC/가로형** = GPT v0.1.126의 PC/웹 레이아웃을 CSS로 이식(아래 v0.4.0 절).
  - 세로형과 가로형은 **같은 DOM·같은 JS**를 쓰고, 레이아웃만 CSS 미디어쿼리로 갈린다. 한쪽을 고칠 때 다른 쪽을 덮어쓰지 말 것.

## CSS 보호 구간 (한쪽 수정 시 다른 쪽 덮어쓰기 금지)

- **세로형 전용 규칙**: `@media (max-width:849px) and (orientation:portrait){ ... }` 블록(다수, CSS 중간~끝까지 분산)과 그 안의 `(max-height:700px)` 변형.
  - 이 블록들에는 `#gameViewport #gameStage ...` 접두사가 붙은 세로형 3박스(상대 계정·MISSION·내 계정 기둥 + 중앙 보드) 레이아웃, 점수 배지(`.portrait-score`, `.profile-score-badge`), `#cpuTurnChips/#youTurnChips`(N고·N뻑 칩), `charSelect` 외형 등이 들어 있다.
  - **세로형 규칙은 반드시 위 미디어쿼리 안에만 둔다.** 밖으로 나오면 PC/가로 화면을 오염시킨다.
- **PC/가로형 전용 규칙 (v0.4.0 이식분)**: `<style>` 맨 끝의 두 블록.
  1. `@media (min-width:850px), (orientation:landscape){ ... }` — v0.1.126 3열 레일 레이아웃
     - 좌측 레일: `#gameInfo`(위) → `#cpuProfile` → `#missionBox` → `#youProfile` + `.actions`(세로 3버튼) → `.info-actions`(3+2 배열)
     - 중앙: `#cpuLine`(점수 줄) → `.cpu-seat` → `.shared`(더미·바닥패·안내) → `#youLine` → `.you-seat`(손패)
     - 우측: `#cpuEat`(위) / `#youEat`(아래)
     - 구현 방식: `.top-band`, `.arena`, `.bottom-band`(v0.3.9의 세로형 밴드 래퍼)을 `grid-area:1 / 1 / -1 / -1` + `pointer-events:none`인 **투명 오버레이 그리드**로 바꾸고, 각 자식을 v0.1.126과 같은 셀에 `grid-area`로 배치한다. `#leftStack`은 전역 `display:contents`.
     - 주의: 이 블록은 오버레이 래퍼의 `display:grid`, `grid-template-columns/rows`, 자식들의 `grid-area`를 덮어쓴다. 세로형은 이 블록을 매치하지 않으므로 영향 없음.
  2. `@media (max-height:520px) and (orientation:landscape) and (max-width:1000px){ ... }` — 폰 가로 압축(v0.1.126의 phone-landscape 규칙 재현). `#gameInfo` 숨김, 프로필 초압축, `.actions` 가로 1줄, `.info-actions` 2줄.
  - 이 두 블록 밖에 가로형 전용 규칙을 새로 두지 말고, 가로형 수정은 이 두 블록 안에서 할 것(그래야 세로형이 안전).

## v0.4.0 통합본 (PC/가로형 v0.1.126 레이아웃 이식)

- v0.3.9의 세로형 DOM/JS/CSS는 그대로 두고, `<style>` 끝에 가로형 전용 블록 2개를 추가해 v0.1.126 레이아웃을 재현했다.
  - `.table` = `grid-template-columns: calc(clamp(155px,16vw,236px) + clamp(40px,5.7cqw,79px)) minmax(0,1fr) clamp(160px,22vw,295px)`, 5행(`--v40-gap`, `--v40-score-row`, `--v40-seat` = `(100% - gap*2)/3`).
  - `.top-band`/`.arena`/`.bottom-band` 오버레이 그리드 + 전역 `#leftStack{display:contents}`.
  - `#cpuLine`: `seriesStatus`(왼쪽, 말줄임) + `seriesDoubleCount` + `.score-stack`(오른쪽: `#cpuScore` + `#cpuPpeokCount`) 한 줄.
  - `#youLine`: `#round`(왼쪽) + `.score-stack`(`#youScore` + `#youPpeokCount`)(오른쪽).
  - `#missionBox`: v0.1.123 디자인(무지개 `#missionTitle`, 좌 `#missionKind` / 우 `#missionReward`, `#missionProgress`, 하단 `#missionCards` 1~3장). 가로형에서는 `align-self:stretch`로 좌측 레일 3행을 채운다(세로형 `seriesBox`가 DOM에 없으므로).
  - 프로필(`#cpuProfile`/`#youProfile`): 가로형에서는 아바타+`who`(이름·역할)→`bank`→`level-progress`→`records` 세로 정렬(`grid-template-areas:"ava who" "ava bank" "ava level" "ava rec"`).
  - `.actions`: 세로 1열 3버튼, 위에서 `#start`(다시 시작) → `#hide`(히든) → `#scan`(스캔). (v0.1.126의 `guideMute` 버튼은 v0.3.9에 없고 설정 팝업의 `hiddenScanVoiceMuted` 토글로 대체됨.)
  - `.info-actions`: 3+2 배열(소리 켜짐/게임 방법/캐릭터 → 설정/전체 화면 span2). v0.1.126의 3버튼(소리/게임 방법/설정) + 우리 추가 버튼 2개.
  - `#youProfile`/`.actions`는 좌측 레일 하단(행 4~5)에서 `.info-actions` 높이(`--v40-info-h`)만큼 띄움.
  - 먹은 패 `.capture`는 v0.3.9 컴팩트 겹침 디자인 그대로(우측 열 282~295px).
- v0.1.126과 의도적으로 다른 점: DOM은 v0.3.9 그대로(10인 캐릭터 아바타·말풍선 `.char-bubble`·비밀 흔들기 배지 등 포함). 프로필 높이·MISSION 박스 높이·info 버튼 2줄 등은 우리 UI 요소 때문에 v0.1.126과 수치가 조금 다르다.
- `title`: `히든맞고 v0.4.0 통합본` / 헤더 `.version`: `v0.4.0 통합본 · 체험판` / 캐릭터 선택 eyebrow: `HIDDEN MATGO v0.4.0 통합본 · CHARACTER SELECT`.

## 이전 버전 메모 (v0.3.x — 세로형 기준, 전부 이 통합본에 포함)

- v0.3.7(항목21): 히든 흔들기(비밀 흔들기) 상태는 `game.hiddenShake[owner]`, 원천 상태는 `game.shaken`, `game.cpuShaken`, `game.fourCombo`, `game.shakeOffered`에 있다.
  - 표시/공개 여부는 `isShakeVisibleTo(owner, viewer, revealed)`로만 판정한다(owner===0 하드코딩 금지).
  - **온라인 1:1 PvP 서버 동기화 시**: 흔들기 원천 필드(`hiddenShake`, `shaken`, `cpuShaken`, `fourCombo`, `shakeOffered`)와 비밀 흔들기 여부는 상대 클라이언트로 직렬화/브로드캐스트하지 말 것. `pending.hiddenShake` 공개는 `reveal()` 시점의 공개 이벤트(또는 판 종료 정산)에서만 전송하고, 그 전까지 상대 화면에는 배너·반응 멘트·음성·상태 표시를 보내지 않는다.
- 모든 대국 중 선택(바닥 같은 달 2장 선택, 9월 열끗/쌍피, 흔들기, 고/스톱, 총통 고/스톱, 쓰리뻑, 스페셜 히든패 선택)에는 7초 카운트다운과 0초 자동 선택이 적용된다(`chooseTimed`, `choiceCountdown`, `selectCapture`, `chooseSpecialCapture`).

- v0.3.8(세로형 전용 작업, 가로형 CSS 불변):
  - 항목1 9월 열끗↔쌍피 중복 팝업: `game.cupAutoOfferedTurn`(턴 키 `cupTurnKey()`: turns[0]+':'+turns[1], pending 있으면 owner 차례 반영)로 같은 턴 자동 팝업(`offerCupSwitch`) 1회만. `chooseSeptember(0)`·`editCup`·`offerCupSwitch` 오픈 시 턴 키 마크, 가드로 막히면 `game.cupOfferKey`만 갱신(다음 턴·점수 상태 변경 시 재제공). 수동 전환(9월 패 탭 `editCup`, 고/스톱 창 전환 버튼)은 무제한 유지.
  - 항목2 카운트다운 음성: `countdownVoice` 상태 + `startCountdownVoice()/stopCountdownVoice()/countdownVoiceTick(session,remaining)` — `choiceCountdown(secondsEl,deadline,session)`에서 매 초 한국어 TTS("7"…"1", muted 존중). `chooseTimed`·`selectCapture`·`chooseSpecialCapture`에 세션 연결, 수동 선택/닫힘 시 즉시 `stopCountdownVoice()`. 0초 타임아웃은 `randomTimedChoice(dialog,fallback)`(보이는 `button[value]` 중 `cup` 토글 제외 무작위), `selectCapture`는 `matches` 중 무작위. `stopVoices()`는 카운트다운 발성이 끊기면 `countdownVoice.second=null`로 다음 틱 재발성.
  - 항목3 히든/스캔 음성: `announceHiddenUse()`는 `pickKoVoice()`+`fallbackOnStall:true`(TTS onstart watchdog 800ms 후 hidden.mp3 폴백), 히든 버튼 클릭에서 `unlock()`. 스캔 결과는 `playEffect`에서 [녹음 큐 scan-ok/scan-no.mp3] → `queueScanResultIntro(scanner,hit)`의 `SCAN_RESULT_VOICE_POOLS`('0-hit'/'0-miss'/'1-hit'/'1-miss' 전용 풀) → `charEffectReaction` 캐릭터 TTS 순. `charSay`는 `canSpeech()`이면 ko 음성 객체가 없어도 lang='ko-KR' TTS 시도. `scanCard`의 win-pi/lose-pi는 non-urgent.
  - 항목4 Non-blocking: `waitPresentation(ms)`/`pausePresentation(ms)`+`presentationSkipBurst`, `dismissTransientPopups()`, `skipPresentation()`, `resetPresentationSkip()`. 화면 `pointerdown`/Enter(열린 dialog 내부 제외) 시 진행 중 음성·일회성 팝업(overlay·hiddenResults·fxPop 등) 정리 후 연출 대기 즉시 해제. 사용자 시작 액션(`play`·`scan`·`useCupControl`·`useHandBonus`·hide 버튼·`begin`)에서 버스트 리셋, 흐름 종료 시(`play`/`scanCard`/`useCupControl`/`begin`)에도 리셋.
  - 항목5 점수 박스 동일화: 세로형 @media 끝 CSS에서 `#cpuEat>#cpuScoreBadge`/`#youEat>#youScoreBadge`(+ `:has(.go-count-badge/.ppeok-count:not([hidden]))` 변형) 공통 고정 규칙으로 양쪽 모두 padding 2px 5px·gap 3px·span clamp(10.5px,2.75cqw,12px)·b clamp(13.5px,3.75cqw,16.5px) 강제(실측 차 0px).
  - 항목6 코인 연출: `animateCoinsTransfer` 재작성 — `popover="manual"` top-layer 레이어(z-index 9999), 38~50px 골드 스택(₩ 디스크·하이라이트·그림자), 좌표·호 궤적 화면 안 클램프, 1240~1310ms(+스택별 90ms 지연), `playCoinJingle`(Web Audio, 15 clinks, muted 존중). `coinTransferEl`은 `'mission'`(MISSION 박스) 지원. 호출: `coinCardReward`(돼지·황금), `resolvePpeok`, `checkMissions`(coin 보상, 'mission'→계정), `finish`(승리 정산, 패자→승자, dialog.showModal 뒤).
  - 항목7 스캔 결과 팝업: `showScanResult` 빈자리 안내를 제목 줄로 합침, 세로형 CSS에서 `#hiddenResults` grid 행 auto·overflow visible·패널 하단 패딩 7px·한 장짜리 패널 카드 clamp(30px,min(12cqw,4.6cqh),46px)(`:only-child`만). 팝업 존 최소 높이(110)는 그대로 유지.
  - 항목8·9 어필 멘트: `EXTRA_LINES_8`(10인 캐릭터 hidden·reveal·scanOk·scanMiss·scanCaught 각 3줄) + `V038_APPEAL`(cup/special/hiddenBonus/hiddenShake/hiddenJjok/hiddenTtadak/hiddenSweep) + `AWARD_PHRASES['히든 쪽/따닥/판쓸']` 신설·'히든 자뻑/히든 뻑 회수' 보강. 비밀 흔들기 어필은 owner===0 메시지에만.

- v0.3.9(코인 10억 통일):
  - 초기 보유 코인/자동 충전 금액 상수 `startingCoins=1_000_000_000`(플레이어), `cpuStartingCoins=1_000_000_000`(컴퓨터) — 양쪽 모두 10억.
  - 로드 시 마이그레이션 `profile.startingCoinsV39`: 기존 저장 잔액이 10억 미만이면 각각 10억으로 충전, 10억 이상 보유 유저 잔액은 그대로 보존(깎지 않음). `startingCoinsV84` 블록 다음에 실행.
  - `autoRechargeBroke(stake=series?.stake??1000)`: 잔액이 `Math.max(1, roomMinimum[stake])` 미만(0 이하 포함, 현재 방 입장/베팅 불가 수준)이면 `startingCoins`/`cpuStartingCoins`(10억)로 자동 충전하고 충전된 owner 배열(0=나,1=컴퓨터)을 반환. 충전 시 `saveProfile()`+`wallet()` 즉시 호출.
  - 호출 지점: 로드 직후, `startMatchAfterChar`(방 선택 전, stake 1000 기준), `begin()`(다음 판 진입 시 series.stake 기준), `coinCardReward()`(황금패·돼지패 정산 후), `resolvePpeok()`(뻑 보상 정산 후), `finish()`(정산·연승 보너스 반영 후). `saveProfile()`은 이제 CPU 잔액을 조용히 채우지 않고 비정상(NaN/Infinity) 값만 보정하므로 자동 충전은 항상 `autoRechargeBroke`를 거친다.
  - 안내/로그: 상태줄 `message()`와 코인 이동 라벨에 `… 자동 충전 +1,000,000,000 코인 (10억)` 문구(`rechargeNoticeText(owners)`) 추가. 대국 중 충전은 `game.autoRecharges`에 기록해 `finish()`의 코인 정산 로그(`coinLines`)에 `내/컴퓨터 자동 충전 | +1,000,000,000 코인 (10억)` 행으로 표시하고, 플레이어 측 대국 중 충전액은 `기타 대국 보상` 계산에서 차감한다. 정산 후 충전도 같은 행으로 표시.

## 앞으로 수정·버전업 규칙 (SSOT)

1. 모든 수정은 이 통합본에서만 하고, 버전을 올릴 때(예: v0.4.1) `<title>`, 헤더 `.version`, 캐릭터 선택 eyebrow, 이 AGENTS.md의 버전 표기를 함께 갱신한다.
2. 가로형/세로형 중 한쪽 레이아웃을 바꿀 때는 반드시 해당 미디어쿼리 블록 안에서만 바꾸고, 다른 쪽의 실측(가로 1280×720·1440×900·1920×1080·844×390 / 세로 390×844·360×780·360×640)을 다시 확인한다.
3. 병합할 때 이전 버전(v0.3.9 / v0.1.126 등)의 ZIP을 또 다른 기준으로 삼지 말고 이 통합본을 기준으로 3-way 병합한다.
4. 자산(`assets/`)은 지우지 말 것: v0.1.x 자산(카드 PNG·음성·연승 아트)과 v0.2.0/v0.3.7 자산(10인 캐릭터·보이스·《바투》 FX/BGM·똥쌌네 음성)을 모두 쓰고 있다.
