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

## 매물 유형 매핑 (index.html)

- `SH-0001` 송암빌딩 7층 전층 통임대 → `data-type="office"` (사무실)
- 샘플 A 역삼동 699-13 단독 사옥 통임대 → `data-type="building"` (꼬마빌딩)
- 샘플 B 역삼동 704-1 단독 사옥 통임대 → `data-type="building"` (꼬마빌딩)
- 상가·고급주택은 등록 매물이 없어 빈 상태 안내 + 30초 상담 버튼을 보여 줍니다.

새 매물을 추가할 때는 `<article class="card" data-type="office|retail|luxury|building" data-key="...">` 형식으로 넣으면 해당 탭에 자동으로 잡힙니다.
