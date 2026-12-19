# 꿀픽박스 · 오늘의 마감임박 특가

꿀픽박스(YouTube·TikTok @kkulpick_box · 네이버 클립 @kkulpick_kr)의 추천템 특가를 모아 두는 페이지입니다. 생활·뷰티·디지털 꿀템을 직접 써보고 올립니다.
GitHub Pages로 `https://kkulpick-kr.github.io/` 에서 열립니다.

- `index.html` — 화면 (디자인·스크립트). 수정할 일 거의 없음
- `items.json` — **상품 목록. 여기만 고치면 사이트에 바로 반영됩니다**

---

## 상품 추가하는 방법

1. 쿠팡 파트너스에서 상품을 골라 **간편 링크(`https://link.coupang.com/a/...`)** 를 복사합니다.
2. `items.json` 의 `items` 배열 **맨 끝**(준비 중 `pending` 자리 앞)에 아래 형식으로 한 칸 추가합니다. 페이지에는 **최신 상품이 맨 위(최신순)** 로 나오고, 준비 중 자리는 항상 맨 아래에 남습니다.

```json
{
  "id": "living-001",
  "status": "live",
  "category": "living",
  "title": "크리넥스 안심 천연펄프 키친타월 12롤",
  "image": "https://...",
  "price": 11900,
  "originalPrice": 54000,
  "discount": 77,
  "note": "무료배송 · 내일 도착 · 리뷰 10만",
  "link": "https://link.coupang.com/a/..."
}
```

| 필드 | 설명 |
| --- | --- |
| `id` | 고유 ID. 겹치지 않게 (예: `living-001`) |
| `status` | `live` = 링크 연결됨 / `pending` = 준비 중 |
| `category` | `living` · `beauty` · `digital` 중 하나 |
| `title` | 상품 이름 (판매처 표기 그대로) |
| `image` | 상품 이미지 경로(`assets/…`) 또는 URL. 비우면 준비 중 아이콘 표시 |
| `price` | 판매가. 숫자만. 특가가 수시로 바뀌면 `null` |
| `priceText` | `price`가 `null`일 때 대신 보여줄 문구 (예: `지금 특가 확인`) |
| `originalPrice` | 정가. 숫자만. 없으면 `null` |
| `discount` | 할인율(%). `null`이면 정가·판매가로 자동 계산 |
| `note` | 한 줄 설명 (배송·리뷰 등) |
| `link` | **쿠팡 파트너스 링크만** |
| `links` | (선택) 색상·옵션별 파트너스 링크가 여러 개일 때: `[{ "label": "화이트", "link": "https://link.coupang.com/a/...", "swatch": "white" }]`. 있으면 카드 버튼이 옵션별 2개로 나뉩니다. `swatch`는 `white`·`black` 중 하나(없어도 됨) |

3. 맨 위 `"updatedAt"` 을 그날 날짜로 바꿉니다. (예: `"2026-12-14"`)

준비 중(`pending`) 자리는 페이지에 **"링크 연결 대기 중 (곧 오픈)"** 으로 표시되고, 링크를 넣어
`live` 로 바꾸면 바로 상품 카드 + **"특가 보러 가기"** 버튼으로 바뀝니다.

## 꼭 지키는 것

- 대가성 문구는 페이지 하단에 항상 노출됩니다.
  `이 포스팅은 쿠팡 파트너스 활동의 일환으로, 이에 따른 일정액의 수수료를 제공받습니다.`
- 임의의 테스트 링크, 타사 제휴 링크, 단축 URL은 넣지 않습니다.
- 주소와 제목에는 `coupang` 영문 표기를 쓰지 않습니다. (상표 사용 이슈 방지)
- 수시로 바뀌는 가격은 카드에 숫자로 박지 않고 `priceText`(예: `지금 특가 확인`)로 표기합니다.
- 가격·재고는 판매처 기준이므로 시간이 지나면 실제와 다를 수 있습니다.

## 배포

`main` 브랜치 루트가 그대로 웹에 올라갑니다. 커밋 후 푸시하면 1분 안에 반영됩니다.

```bash
git add -A && git commit -m "update deals" && git push
```
