# stay.wise.kr 살림팁 모음 (GitHub Pages)

`@stay.wise.kr` 인스타그램 게시물·자동 DM과 연결하는 **모바일 퍼스트 살림팁·재료링크 페이지**입니다.

- 사이트 주소: https://jhoo000.github.io
- 팁 001: https://jhoo000.github.io/tips/001-mold.html

## 파일 구성

```
index.html                          살림팁 모음 인덱스
tips/001-mold.html                  창틀 실리콘 곰팡이 제거법
assets/style.css                    공용 모바일 스타일 (모든 팁 페이지가 같이 씀)
assets/tips/001-mold-cover.png      팁 001 대표 이미지 (인스타 캐러셀 1장)
```

## 쿠팡 파트너스 링크 교체 (10초)

`tips/001-mold.html` 맨 위 `<script>` 안의 `TIP_CONFIG`에서 `productUrl` 한 줄만 바꾸면 됩니다.

```js
window.TIP_CONFIG = {
  productUrl:   "https://link.coupang.com/a/여기에링크",  // ← 여기만!
  productName:  "청정세상 붓으로 바르는 곰팡이 제거제 (붓포함), 500g, 1개",
  productPrice: "14,900원",        // 선택
  heroImage:    "../assets/tips/001-mold-cover.png"  // 선택: 대표 이미지
};
```

- `productUrl`이 비어 있으면 버튼은 **“🔗 구매 링크 준비 중”** 상태(`#link-pending`)로 표시됩니다.
- 링크를 넣으면 '핵심 재료' 카드와 꿀팁 속 링크가 **쿠팡 파트너스 링크(`rel="sponsored nofollow"`, 새 창)**로 자동 전환됩니다.

## 새 팁 추가하기

1. `tips/001-mold.html`을 복사해서 `tips/002-원하는이름.html`로 저장
2. 제목·내용·`TIP_CONFIG`만 바꾸기
3. `index.html`의 `.tip-list`에 카드 한 줄 추가

## GitHub Pages 설정

Settings → Pages → Source: **Deploy from a branch** → Branch: `main` / `(root)`
