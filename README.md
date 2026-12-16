# sinhwa-listings

신화공인중개사사무소 · 빌딩각 매물 홍보 페이지 (강남 사무실·상가·고급주택·꼬마빌딩)

- 공개 주소: https://2191lsh-gif.github.io/sinhwa-listings/
- 구성: `index.html` (단일 페이지, 모바일 우선 반응형), `assets/` (매물 사진·로고·샘플 일러스트)
- SH-0001(논현동 84 송암빌딩 7층)은 실사진, 샘플 A·B는 시안용 예시 매물입니다.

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

한글 주소(`?region=강남`, `?region=강남구`)도 같은 지역으로 열립니다. 페이지에서 지역 칩을 눌러도 주소와 `유형 링크` 복사 값이 함께 바뀝니다.

## 매물 유형·지역 매핑 (index.html)

- `SH-0001` 송암빌딩 7층 전층 통임대 → `data-type="office"` (사무실), `data-region="강남"`
- 샘플 A 역삼동 699-13 단독 사옥 통임대 → `data-type="building"` (꼬마빌딩), `data-region="강남"`
- 샘플 B 역삼동 704-1 단독 사옥 통임대 → `data-type="building"` (꼬마빌딩), `data-region="강남"`
- 검색창은 `data-key`로 걸리므로 `논현동`·`역삼동`·`강남` 모두 검색됩니다.
- 서초·송파·용산·성동은 등록 매물이 없어 "지역 매물이 준비 중입니다" 안내 + 30초 상담 버튼을 보여 줍니다.
- 상가·고급주택은 등록 매물이 없어 빈 상태 안내 + 30초 상담 버튼을 보여 줍니다.

새 매물을 추가할 때는 `<article class="card" data-type="office|retail|luxury|building" data-region="강남|서초|송파|용산|성동" data-key="...">` 형식으로 넣으면 해당 탭·지역에 자동으로 잡힙니다.
