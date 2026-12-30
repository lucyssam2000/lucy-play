# 🎡 루시 플레이 (LUCY PLAY)

루시 쌤의 교실 웹앱과 게임 13종을 한눈에 모아 놓은 **이상한 나라의 앨리스** 콘셉트의 교실 놀이방 포털입니다.
별빛 가득한 장미 정원에서 앨리스 복장(하늘색 퍼프 소매 원피스·하얀 둥근 카라·하양 앞치마·분홍 리본 머리띠·하늘색 구두)의 루시가 시계 든 흰 토끼·카드 병정들과 함께 3단 케이크와 꽃무늬 찻잔으로 **티파티(다과회)**를 즐기고, 오른쪽 금 프레임에는 하트 여왕님 왕관이 빛납니다.

- 주소: https://lucyssam2000.github.io/lucy-play/
- 전자칠판(1920×1080)과 스마트폰(390×844)에 모두 맞춘 반응형 단일 `index.html`
- 카드를 누르면 새 탭에서 해당 앱이 바로 열립니다 (`target="_blank" rel="noopener"`)

## 구역과 앱 (13종)

### 📸 포토존 (4)
| 앱 | 주소 |
|---|---|
| 새해 포토카드 | https://lucyssam2000.github.io/lucy-newyears/ |
| 추억 영상 만들기 | https://lucyssam2000.github.io/lucy-memory/ |
| 생일 포토카드 | https://lucyssam2000.github.io/lucy-birthday/ |
| 추억네컷 | https://lucyssam2000.github.io/lucy-photo/ |

### 👩‍🍳 꼬마 요리사 전루시 시리즈 (4)
| 앱 | 주소 |
|---|---|
| 🍲 마라탕 만들기 | https://lucyssam2000.github.io/lucy-maratang/ |
| 🍢 꼬지 숯불구이 | https://lucyssam2000.github.io/lucy-ggoci/ |
| 🍰 따끈따끈 베이커리 | https://lucyssam2000.github.io/lucy-bakery/ |
| 👵 할머니 손맛 케이크 하우스 | https://lucyssam2000.github.io/lucy-cakehouse/ |

### 🎮 교실 대결 게임존 (5)
| 앱 | 주소 |
|---|---|
| 🌙 한밤중 편의점 | https://lucyssam2000.github.io/lucy-convenience/ |
| 🍠 겨울밤 군고구마 트럭 | https://lucyssam2000.github.io/lucy-goguma/ |
| 🐟 붕어빵 장사 | https://muse.ai/s/bungeobbang-jangsa-lxb6xcxcbw3mtxb/X2ymoFp1pJIWDB99gOPEsGdiR_-ULEKw4GzhZBb_MpI |
| 🎨 피카소 vs 샤갈 미술학원 | https://muse.ai/s/pikaso-vs-syagal-geurim-daegyeol-mxk6xcxmgxnxfmxxxo/TNrK3cUoSCwT3qBIvG8SQHvXyKlwBygm4io-Su1iMvU |
| 🌱 무한 쑥쑥 계단 | https://lucyssam2000.github.io/lucy-ssukssuk/ |

> 🌱 **무한 쑥쑥 계단** — 4월 봄 뉴욕 첼시 빨간 벽돌 계단을 걸어 오르며 브로콜리·시금치 파워로 건강 수명을 늘리는 2팀 대결 게임!

## 기능

- 상단 **필터 칩**(`전체 보기` · `📸 포토존` · `👩‍🍳 꼬마 요리사` · `🎮 교실 대결`)으로 한 구역만 크게 펼쳐 보기
- `?zone=photo` / `?zone=cook` / `?zone=game` 주소로 특정 구역만 바로 열기
- 키보드 ← → 로 카드 이동, 칩에서는 ← → / Home / End
- 카드 터치감: 드래그·길게 누르기·글자 선택 방지 (`user-select:none`, `-webkit-tap-highlight-color:transparent`)
- 내장 폰트: `Jua`(제목·배지) + `Pretendard`(본문) — `assets/fonts/`의 로컬 파일
- 스마트폰 홈 화면에 추가하면 설치된 앱처럼 열림 (`display: standalone`, 금색 왕관·분홍 리본·금색 `LUCY`/`PLAY` 아이콘 사용)

## 구성

```
index.html                  포털 본체 (HTML + CSS + JS 한 파일)
manifest.webmanifest        홈 화면 앱(PWA) 매니페스트 — 이름·아이콘·테마색(#0e1538)
assets/
  icon-192.png / icon-512.png              홈 화면 아이콘 (purpose any, 남색 별빛 배경 가득 + 금색 왕관·분홍 리본 + 금색 LUCY / P L A Y)
  icon-maskable-192.png / -512.png         안드로이드 적응형 아이콘 (purpose maskable, 안전 영역 80% 원 안에 왕관·LUCY·PLAY)
  apple-touch-icon.png                     iOS 홈 화면 아이콘 (180×180)
  alice-banner.webp         상단 티파티 배너 일러스트 (1728×576)
  alice-banner-s.webp       모바일용 배너 (864×288)
  lucy-head.webp            앨리스 루시 얼굴 배지 (510×510)
  fonts/                    Jua-Regular.ttf · PretendardVariable.woff2
  thumbs/*.webp             카드 미리보기 13종 (640×400)
README.md
```

## 앱을 추가하려면

`index.html`의 해당 구역 `.zone-grid` 안에 카드 하나를 복사해 `href`·`data-id`·이름·설명·태그·썸네일만 바꾸면 됩니다.
썸네일은 `640×400` WebP로 만들어 `assets/thumbs/`에 넣습니다.

## 배포

`main` 브랜치에 푸시하면 GitHub Pages(`https://lucyssam2000.github.io/lucy-play/`)로 배포됩니다.
