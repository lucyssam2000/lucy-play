# 🎡 루시 플레이 (LUCY PLAY)

루시 쌤의 교실 웹앱과 게임 14종 + 🏡 놀이하우스 2곳(루시의 플레이하우스·루시의 파리 에어비앤비)을 한눈에 모아 놓은 **이상한 나라의 앨리스** 콘셉트의 교실 놀이방 포털입니다.
별빛 가득한 장미 정원에서 앨리스 복장(하늘색 퍼프 소매 원피스·하얀 둥근 카라·하양 앞치마·분홍 리본 머리띠·하늘색 구두)의 루시가 시계 든 흰 토끼·카드 병정들과 함께 3단 케이크와 꽃무늬 찻잔으로 **티파티(다과회)**를 즐기고, 오른쪽 금 프레임에는 하트 여왕님 왕관이 빛납니다.

- 주소: https://lucyssam2000.github.io/lucy-play/
- 전자칠판(1920×1080)과 스마트폰(390×844)에 모두 맞춘 반응형 단일 `index.html`
- 카드를 누르면 새 탭에서 해당 앱이 바로 열립니다 (`target="_blank" rel="noopener"`)

## 4구역과 앱 (14종 + 🏡 놀이하우스 2곳)

### 1구역 · 📸 포토존 — 사진 찍기 (4)
| 앱 | 주소 |
|---|---|
| 추억네컷 | https://lucyssam2000.github.io/lucy-photo/ |
| 추억 영상 만들기 | https://lucyssam2000.github.io/lucy-memory/ |
| 생일 포토카드 | https://lucyssam2000.github.io/lucy-birthday/ |
| 새해 포토카드 | https://lucyssam2000.github.io/lucy-newyears/ |

### 2구역 · 👩‍🍳 꼬마 요리사 시리즈 (4)
| 앱 | 주소 |
|---|---|
| 🍲 마라탕 만들기 | https://lucyssam2000.github.io/lucy-maratang/ |
| 🍢 꼬지 숯불구이 | https://lucyssam2000.github.io/lucy-ggoci/ |
| 🍰 따끈따끈 베이커리 | https://lucyssam2000.github.io/lucy-bakery/ |
| 👵 할머니 손맛 케이크 하우스 | https://lucyssam2000.github.io/lucy-cakehouse/ |

### 3구역 · 🎮 교실 대결 게임존 (6) — 데스크톱 3열 × 2줄 / 모바일 2열
| 앱 | 주소 |
|---|---|
| 🌙 한밤중 편의점 | https://lucyssam2000.github.io/lucy-convenience/ |
| 🍠 겨울밤 군고구마 트럭 | https://lucyssam2000.github.io/lucy-goguma/ |
| 🐟 붕어빵 장사 | https://muse.ai/s/bungeobbang-jangsa-lxb6xcxcbw3mtxb/X2ymoFp1pJIWDB99gOPEsGdiR_-ULEKw4GzhZBb_MpI |
| 🎨 피카소 vs 샤갈 미술학원 | https://muse.ai/s/pikaso-vs-syagal-geurim-daegyeol-mxk6xcxmgxnxfmxxxo/TNrK3cUoSCwT3qBIvG8SQHvXyKlwBygm4io-Su1iMvU |
| 🌱 무한 쑥쑥 계단 | https://lucyssam2000.github.io/lucy-ssukssuk/ |
| 📦 파리 꼬팡! | https://lucyssam2000.github.io/lucy-kkopang/ |

> 📦 **파리 꼬팡!** — 파리 에펠탑 골목을 꼬팡 트럭으로 달리며 택배를 휙 던져 배달하는 30초 2팀 대결 게임!
> 🌱 **무한 쑥쑥 계단** — 4월 봄 뉴욕 첼시 빨간 벽돌 계단을 걸어 오르며 브로콜리·시금치 파워로 건강 수명을 늘리는 2팀 대결 게임!

### 4구역 · 🏠 루시의 플레이하우스에서 함께 놀아요 (OPEN · 카드 2장)
- 두 집 카드가 `.house-stack` 안에 나란히 있어요. **지금 열려 있어요!**
  - 🏡 **루시의 플레이하우스** (`#houseBtn`) → **`https://lucyssam2000.github.io/lucy-playhouse/`**
  - 🇫🇷 **루시의 파리 에어비앤비** (`#parisBtn`) → **`https://lucyssam2000.github.io/lucy-paris/`** — `assets/thumbs/paris.webp`(840×840, `lucy-paris/assets/paris-exterior.webp`를 수화 외관이 잘 보이게 정사각 크롭), 파리지엔 블루 제목·하늘빛 `🇫🇷 파리 집에 놀러 가기!` 버튼·분홍 `OPEN NOW` 리본, 방 칩 5종(🥖 블랑제리 · 📸 스냅사진관 · 🎨 미술방 · 👗 아틀리에 · 🎁 기념품샵 — 2열×3줄, 마지막 칩 가운데), 낮/노을/밤 테마를 플레이하우스와 함께 따라가며 밤에는 발코니 창문 8곳 불빛 + 파란 문 옆 벽등(`.paris-lamp`)이 켜져요.
  - 데스크톱(≥1181px)은 플레이하우스 포스터(위) + 파리 에어비앤비 가로형 엽서 카드(아래, 정사각 수화 + 오른쪽 글) 세로 2단, 모바일(≤760px)·태블릿은 두 카드가 위아래 포스터로 쌓여요. `🏠 함께 놀기` 필터(`?zone=playhouse`)에서는 데스크톱에서 두 집 포스터가 나란히 크게 펼쳐집니다.
- **지금 열려 있어요!** 카드를 누르면 새 탭에서 해당 집이 바로 열립니다 (`<a target="_blank" rel="noopener">`).
- 동화책 포스터 스타일: **`assets/house-nj.webp` 수화** — 빨간 머리 앤의 초록 지붕 집 감성인 뉴저지 3층 하얀 집 + 큰 봄 가로수 + 노란 올드 비틀(1344×756, 1:1 포스터 크롭 `object-position:26.7%`).
- **🌗 낮/노을/밤 자동 테마**: 폰 시간으로 `07:00~16:59` 낮(기본 봄 햇살) · `17:00~18:59` 노을(따뜻한 `soft-light`+`multiply` 그라데이션) · `19:00~06:59` 밤(`brightness(0.58) saturate(0.88)` + 남색 밤하늘 그라데이션 + 창문 10곳의 따뜻한 노란 불빛 + 하늘 별 12개 + 가랜드·랜턴 밝게). 카드 왼쪽 위 모서리의 작고 귀여운 반투명 **`☀️/🌇/🌙` 버튼**(`#houseThemeBtn`)을 탭하면 `자동 → 낮 → 노을 → 밤` 순환(`localStorage` `lucyPlay.houseTheme` 저장).
- **✨ 포치 꼬마전구 가랜드**: 포치 처마 가로선 전체(왼쪽 끝→오른쪽 끝)를 살짝 처지는 곡선 스와그 전깃줄로 잇고, 기몭 5개에는 지그재그로 감고, 계단 양쪽 난간을 따라 내리는 따뜻한 꼬마전구 **49구**(`.pg-bulb`, `bulbGlow`) + 웜골드 **포치 랜턴 글로우**(`.porch-lantern`)가 `pointer-events:none`으로 반짝입니다.
- **🌿 가로수 나뭇잎**: 오른쪽 가로수 수관 위에 반투명 수화풍 연두/올리브 나뭇잎 클러스터 7개(`.leaf-cluster`, 6~8초 `leafSway`)가 살랑이고, 부드러운 연두빛 나뭇잎 **10장**(`.tl-drift`)이 대각선으로 회전·좌우 흔들림·페이드하며 천천히 쓸어내립니다(집·지붕·자동차·`OPEN NOW` 배지는 가리지 않음).
- **🏡 포치 호박색 빛 번짐**: 블록 벡터 현관등 SVG는 빼고, `house-nj.webp`의 수채화 랜턴과 어우러지도록 현관문·계단 앞에 은은한 호박색 빛 웅덩이(`.porch-wash`, `mix-blend-mode:screen`)만 둡니다. 테마별 세기: 낮 은은함(`--wl-wash:.16`) · 노을 중간(`.32`) · 밤 은은하게(`.55`).
- 그림 아래 크림빛 이야기 책장에 플레이하우스 방 미리보기 칩 배지 8종(👗 드레스방 · 🫧 슬라임방 · ⌨️ 키캡 클리커방 · 🎨 미술방 · 🍽️ 다이닝룸 · 📻 음악감상실 · 🌙 별빛 다락방 · 🌳 뒷뜰 놀이터 — 2열×4줄, `8개의 방에서 함께 신나게 놀아요`)과 **`🏠 문 열고 놀러 가기!`** 버튼이 있고, 배지는 `OPEN`, 리본은 `OPEN NOW`입니다.

## ✨ 밤의 정원 효과
- **웜라이트 페어리 라이트**: 상단 배너 처마·정원 라인(`.fairy-top`)과 하단(`.fairy-bottom`), 플레이하우스 지붕 처마·마당 가랜드에 전구가 걸려 있고, 전구마다 `animation-delay`가 달라 물결치듯 은은하게 딤↔반짝입니다 (`#ffe599` / `#ffd166`). 전부 `pointer-events:none`.
- **배너 랜턴·별 전구 글로우**: 티파티 배너 원본 좌표(1728×576)에 맞춘 `.hero-lights` SVG 오버레이로 왼쪽 꽃 아치 아래 랜턴 2개, 아치의 매달린 별 전구들에 웜골드 글로우가 서로 다른 주기로 깜빡입니다.
- **통합 별빛 레이어**: 배너 상단을 `mask-image`로 부드럽게 페더링해 남색 제목 영역과 정원이 한 장의 밤 정원으로 이어지고, `.hero-stars` 별빛 포인트가 남색 밤하늘과 정원 위에서 반짝입니다.
- **🍃 바람 · 🎷 재즈 개별 토글 + 🎚️ 볼륨 팝오버** (`#ambDock`, 데스크톱은 배너 우측 상단 / 모바일은 배너 그림 아래 줄): `🍃 바람`과 `🎷 재즈`를 **따로 ON/OFF** 하고, `🎚️ 볼륨`을 누르면 열리는 작은 플로팅 팝오버에서 소리별 **미니 볼륨 슬라이더(0~100%)**를 조절합니다(바깥 클릭·Esc로 닫힘).
  - **🎷 재즈** (`#ambAudio`, `assets/bossa.mp3` — 스팅(Sting) 스타일의 세련되고 차분한 밤의 어쿠스틱 보사노바 재즈 무가사 연주곡, 98초 루프): 나일론 어쿠스틱 기타 핑거스타일 아르페지오 + 우드 업라이트 베이스 + 브러시 스네어·셰이커 + 로즈 일렉트릭 피아노 패드, ~74bpm. 슬라이더 100% = volume `0.433`, **기본 30% = 0.1299(기존 0.13과 동일)**, 2.2초 페이드 인 / 0.9초 페이드 아웃.
  - **🍃 바람** (핑크노이즈 2겹 — ① 부드러운 공기 미풍: bandpass 550Hz Q 0.8 + 0.08Hz 느린 LFO, gain 0.14 / ② 나뭇잎 사라락 스침: bandpass 1350~1850Hz Q 1.3 + 불규칙한 0.16Hz·0.27Hz 느린 LFO, gain 0.08): 슬라이더 100% = 사용자 gain `1.82`(= 1/0.55), **기본 55% = gain 1.0(기존 톤 그대로)**, 마스터 페이드 인/아웃.
  - 조절한 볼륨은 `localStorage`(`lucyPlay.amb.v1`, `{"wind":55,"jazz":30}`)에 저장되어 다음 방문에도 유지됩니다. 브라우저 정책상 사용자 탭 후에만 소리가 납니다.
  - **첫 터치 자동 재생**: 페이지에 처음 닿는 순간(화면 아무 곳이나 첫 `pointerdown` / `click` / `keydown`) 🍃 바람 + 🎷 재즈가 저장된 볼륨 그대로 부드럽게 페이드 인 되며, 1회성(`autoArmed` → `autoStarted`)이라 사용자가 한 번 끈 뒤에는 다시 켜지지 않습니다. 도크의 `🍃 바람` · `🎷 재즈` · `🎚️ 볼륨` 버튼/슬라이더를 먼저 누른 경우엔 그 버튼의 정상 조작만 실행하고 자동 재생은 해제(중복 토글 없음). `load` 시점에 브라우저가 자동 재생을 허용하면 즉시 시작하고, 거부되면 첫 제스처에서 시작합니다. 검증 스냅샷 `window.__lucyAmb().auto` = `{ armed, started, loadPending }`.
  - 검증·디버그용 읽기 전용 스냅샷: `window.__lucyAmb()` / `window.__lucyHouseTheme()`.

## 기능

- 상단 **필터 칩**(`전체 보기` · `📸 포토존` · `👩‍🍳 꼬마 요리사` · `🎮 교실 대결` · `🏠 함께 놀기`)으로 한 구역만 크게 펼쳐 보기
- `?zone=photo` / `?zone=cook` / `?zone=game` / `?zone=playhouse` 주소로 특정 구역만 바로 열기
- 키보드 ← → 로 카드 이동, 칩에서는 ← → / Home / End, Esc로 하우스 모달 닫기
- 카드 터치감: 드래그·길게 누르기·글자 선택 방지 (`user-select:none`, `-webkit-tap-highlight-color:transparent`)
- 내장 폰트: `Jua`(제목·배지) + `Pretendard`(본문) — `assets/fonts/`의 로컬 파일
- 스마트폰 홈 화면에 추가하면 설치된 앱처럼 열림 (`display: standalone`, 금색 왕관·분홍 리본·금색 `LUCY`/`PLAY` 아이콘 사용)

## 구성

```
index.html                  포털 본체 (HTML + CSS + JS + 인라인 SVG 한 파일)
manifest.webmanifest        홈 화면 앱(PWA) 매니페스트 — 이름·아이콘·테마색(#0e1538)
assets/
  icon-192.png / icon-512.png              홈 화면 아이콘 (purpose any)
  icon-maskable-192.png / -512.png         안드로이드 적응형 아이콘 (purpose maskable)
  apple-touch-icon.png                     iOS 홈 화면 아이콘 (180×180)
  alice-banner.webp         상단 티파티 배너 일러스트 (1728×576)
  alice-banner-s.webp       모바일용 배너 (864×288)
  lucy-head.webp            앨리스 루시 얼굴 배지 (510×510)
  house-nj.webp             플레이하우스 수채화 초록 지붕 집 (1344×756)
  thumbs/paris.webp         파리 에어비앤비 수화 외관 정사각 포스터 (840×840)
  bossa.mp3                 밤 정원 보사노바 재즈 BGM (98초, 무가사, 어쿠스틱 기타·우드 베이스·브러시)
  fonts/                    Jua-Regular.ttf · PretendardVariable.woff2
  thumbs/*.webp             카드 미리보기 14종 (640×400, kkopang.webp 포함) + paris.webp(840×840)
README.md
```

## 앱을 추가하려면

`index.html`의 해당 구역 `.zone-grid` 안에 카드 하나를 복사해 `href`·`data-id`·이름·설명·태그·썸네일만 바꾸면 됩니다.
썸네일은 `640×400` WebP로 만들어 `assets/thumbs/`에 넣습니다.

## 배포

`main`과 `gh-pages` 브랜치에 푸시하면 GitHub Pages(`https://lucyssam2000.github.io/lucy-play/`)로 배포됩니다.
