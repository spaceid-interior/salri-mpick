# 살림픽 (@salri_mpick) 링크 모음

인스타그램 **살림픽 | 살림·인테리어 소품**(`@salri_mpick`) 프로필에 거는 모바일 링크 페이지입니다.
GitHub Pages 무료 호스팅 · **https://spaceid-interior.github.io/salri-mpick/**

- 프로필 로고 톤(크림 `#FAEDDD` · 딥그린 `#265833` · 오렌지 `#FF8339`)의 카드형 모바일 페이지
- 상품 목록은 **`items.json`** 하나로 관리합니다. (파일을 고치고 커밋·푸시하면 1분 안에 반영)
- 모든 구매 링크는 쿠팡 파트너스(`AF7049155`, `subid=salrimpick`) 공식 단축 링크입니다.

## 파일 구성

| 파일 | 설명 |
|---|---|
| `index.html` | 페이지 본체 (CSS·JS 포함, 외부 리소스 없음) |
| `items.json` | 상품 목록 데이터 (여기에 한 줄씩 추가) |
| `assets/` | 상품 사진(`post*.webp`), 로고(`logo.jpg`), OG 이미지(`og-image.png`), 아이콘 |
| `favicon.svg` · `robots.txt` · `sitemap.xml` | 검색·공유용 |

## 새 상품 추가하는 법

1. 인스타 게시물 사진을 내려받아 `assets/`에 넣습니다. (권장: 가로 900px, webp/jpg, 200KB 이하)
2. `items.json` 배열 맨 **위**에 새 항목을 한 개 추가합니다. (위에 있을수록 먼저 보임)

```json
{
  "id": "영문-짧은-이름",
  "title": "상품명 그대로",
  "brand": "브랜드",
  "category": "주방정리",
  "desc": "한 줄 설명 (30자 안팎)",
  "link": "https://link.coupang.com/a/단축코드",
  "image": "assets/파일명.webp",
  "alt": "사진 설명",
  "post": "https://www.instagram.com/p/게시물코드/",
  "date": "2026-12-24",
  "new": true
}
```

- `new: true` 는 맨 위 새 상품에만 붙이고, 다음에 새 상품이 올라오면 빼면 됩니다.
- `category` 는 `주방정리`(세이지 칩)·`현관정리`(오렌지 칩) 외 아무 글자나 가능하며, 칩 색은 기본 세이지입니다.
- 쿠팡 링크는 **쿠팡 파트너스 → 링크 생성 → 간편 링크 만들기**에서 그 상품 URL로 발급한 `link.coupang.com/a/...` 주소를 씁니다.
- 새 상품을 올리면 **쿠팡 파트너스 [내 정보 관리] → 웹사이트 목록**에 이 페이지(`https://spaceid-interior.github.io/salri-mpick/`)가 등록돼 있는지 확인합니다.

## 필수 표시

- 쿠팡 파트너스 활동의 일환으로 수수료를 제공받는다는 문구(상단 안내 + 하단 푸터)는 **지우면 안 됩니다.**
- 상품 가격·재고는 적지 않고 "쿠팡에서 확인" 으로 안내합니다. (가격은 수시로 바뀜)

## 최초 배포 기록

- 2026-12-24 · 저장소 `spaceid-interior/salri-mpick` (public) · GitHub Pages(main 브랜치 루트) · 소유 계정 `spaceid-interior`
- 상품 3종: 하부장 슬라이딩 선반(고즈닝) · 틈새 신발장 정리대(일상포인트) · 싱크대 수세미걸이 거치대(원기화)

## 2026-12-24 추가: 여행·숙박 특가 카드

- 상단(안내 문구 아래·상품 목록 위)에 **여행·숙박 특가(광고/AD)** 카드 1장을 `index.html`에 직접 넣었습니다 (items.json 아님 · 살림템 4종 카드와 분리).
- 이미지 `assets/travel_yangyang_cover.webp` (쏘타스위트 양양 그랑베이 카드뉴스 01_cover, 감성 일러스트) · 링크 `https://link.coupang.com/a/jJ4Cqm9OFg`.
- 상단 안내·하단 푸터에 영문 대가성 문구를 병기했습니다.
