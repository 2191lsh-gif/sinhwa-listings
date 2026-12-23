# sinhwa-listings

신화공인중개사사무소 · 빌딩각 매물 홍보 페이지 (강남 사무실·상가·고급주택·꼬마빌딩)

- 공개 주소: https://2191lsh-gif.github.io/sinhwa-listings/
- 구성: `index.html` (단일 페이지), `assets/` (매물 사진, 첫 화면 연출 이미지 hero-wide·hero-tall)
- 공개 매물: SH-0001 (논현동 84 송암빌딩 7층). 공개 전 매물은 넣지 않습니다.

## 유형별 전용 링크

손님에게 보낼 때는 유형별 링크를 그대로 쓰면 해당 탭이 자동으로 열립니다(영문·한글 주소 모두 동작).

| 유형 | 링크 |
| --- | --- |
| 전체 | https://2191lsh-gif.github.io/sinhwa-listings/ |
| 사무실 | https://2191lsh-gif.github.io/sinhwa-listings/?type=office |
| 상가 | https://2191lsh-gif.github.io/sinhwa-listings/?type=retail |
| 고급주택 | https://2191lsh-gif.github.io/sinhwa-listings/?type=luxury |
| 꼬마빌딩 | https://2191lsh-gif.github.io/sinhwa-listings/?type=building |

한글 주소(`?type=사무실`, `?type=상가`, `?type=고급주택`, `?type=꼬마빌딩`)도 같은 탭으로 열립니다.

## 지역별 전용 링크

지역 칩도 같은 방식으로 링크를 만들 수 있습니다(영문·한글 주소 모두 동작). 유형과 지역은 함께 붙일 수 있습니다.

| 지역 | 링크 |
| --- | --- |
| 전체 | https://2191lsh-gif.github.io/sinhwa-listings/ |
| 강남 | https://2191lsh-gif.github.io/sinhwa-listings/?region=gangnam |
| 서초 | https://2191lsh-gif.github.io/sinhwa-listings/?region=seocho |
| 송파 | https://2191lsh-gif.github.io/sinhwa-listings/?region=songpa |
| 용산 | https://2191lsh-gif.github.io/sinhwa-listings/?region=yongsan |
| 성동 | https://2191lsh-gif.github.io/sinhwa-listings/?region=seongdong |

예: 강남 사무실만 보여 주는 링크 → https://2191lsh-gif.github.io/sinhwa-listings/?type=office&region=gangnam

한글 주소(`?region=강남`, `?region=강남구`)도 같은 지역으로 열립니다.

## 매물 추가

`index.html`의 `<script type="application/json" id="data">` 목록에 매물을 넣으면 카드·상세·검색에 자동으로 나옵니다.
매물 하나만 보내는 링크: https://2191lsh-gif.github.io/sinhwa-listings/#SH-0001
