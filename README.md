# reru-picks · 도돌이표 살림 꿀템 모음

스레드 [@reru__n](https://www.threads.com/@reru__n) 에서 소개한 생활꿀템 모음 페이지.
GitHub Pages로 서비스: https://sxxyxn.github.io/reru-picks/

## 구조

```
index.html     페이지 (UI·검색·카테고리 필터)
products.json  상품 목록 (여기만 고치면 페이지에 반영됨)
images/        상품 썸네일
```

## 새 상품 추가하는 법

`products.json`의 `products` 배열 **맨 앞**에 객체 하나를 추가한다 (최신순 정렬).

```json
{
  "id": "spray-mop-2",
  "name": "상품명 (쿠팡 표기 그대로)",
  "option": "색상 · 수량",
  "price": 9820,
  "image": "images/파일명.jpg",
  "url": "https://link.coupang.com/a/XXXX",
  "category": "청소",
  "keywords": ["검색어", "동의어", "쓰임새"],
  "badge": "로켓배송",
  "added": "2026-12-02"
}
```

- `price`는 숫자만 (콤마·원 없이). 화면에서 3자리 콤마와 '원'을 붙인다.
- `category`는 `욕실` / `정리·수납` / `청소` 중 하나. 새 값이 생기면 필터 칩이 자동으로 늘어난다.
- `keywords`는 검색용. 상품명에 없는 말(예: "두루마리", "펜트리")을 넣어두면 검색이 잘 된다.
- `image`는 `images/`에 1:1 정사각 썸네일(500~1000px)을 넣고 상대 경로로 적는다.
- `url`은 쿠팡파트너스 단축 링크.
- `updated` 값을 마지막 수정일로 바꾼다.

## 배포

`main` 브랜치에 push 하면 GitHub Pages가 자동 반영(1분 이내).

```bash
cd work/reru-picks
git add -A && git commit -m "상품 추가: 상품명" && git push
```

## 고지

이 페이지는 쿠팡 파트너스 활동의 일환으로, 이에 따른 일정액의 수수료를 제공받습니다. (페이지 하단 고정 문구 — 빼지 말 것)
