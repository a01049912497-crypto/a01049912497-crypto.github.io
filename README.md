# 땅끝 청년어부 무료 계산기 모음 (허브)

- 저장소: `a01049912497-crypto/a01049912497-crypto.github.io` (Public · GitHub Pages 사용자 사이트)
- 라이브: https://a01049912497-crypto.github.io/
- 구성: `index.html` + `style.css` 정적 2파일 + head의 Google 태그(GA4 `G-Y04ZNLBHTT`, `https://www.googletagmanager.com/gtag/js?id=G-Y04ZNLBHTT`) 한 블록, 서버비 0원. 계산기 카드(`a.tool-card`) 클릭 시 GA4 `tool_click` 이벤트를 보낸다.

## 무엇을 하는 페이지인가

땅끝 청년어부 생존 노트의 무료 웹 계산기 4탄을 한곳에 모아 링크하는 허브다.

| 순서 | 도구 | URL |
|---|---|---|
| 1탄 | 2027 정부지원금 계산기 (실업급여·육아휴직·청년미래적금) | https://a01049912497-crypto.github.io/benefit-calc-2027/ |
| 2탄 | 2027 자동차세·취등록세 감가 계산기 | https://a01049912497-crypto.github.io/car-tax-calc/ |
| 3탄 | 결혼식 축의금·답례품 정산기 | https://a01049912497-crypto.github.io/wedding-gift-calc/ |
| 4탄 | 2027 설 차례상·명절 선물 예산 계산기 | https://a01049912497-crypto.github.io/seollal-calc/ |

- 상단 브랜드·하단 블로그 카드 → 네이버 블로그 `https://blog.naver.com/vinza99` (새 탭 · noopener)
- 1·2·3·4탄 카드 전체가 각 계산기로 가는 링크(모바일에서 카드 아무 데나 눌러도 열림)

## 디자인

- 1탄과 같은 스틸블루 디자인 토큰: `#5B89A8` / 진한 톤 `#3D6A87` / 테두리 `#E5EAF0` / 배경 `#F4F7FA` / 흰 카드 `#FFFFFF`
- 모바일 390px 우선(좌우 여백 16px, 본문 최대 너비 720px), 640px 이상에서 카드 여백 확대
- 이모지 배지(🧮 🚗 💍 🎁 📓 🌊)만 사용, 이미지 파일·웹폰트 요청 없음

## SEO·검증 파일

- `<head>` 인증 메타 태그 2개
  - `<meta name="naver-site-verification" content="fb4e1505477d609ffa5b69dad438318be124cac1" />`
  - `<meta name="google-site-verification" content="kb_CVOMa66ema-GkOToR-Ciz2wQFFdPAmvzMIcVq6nU" />`
- `og:url` · `canonical` = `https://a01049912497-crypto.github.io/`
- JSON-LD `CollectionPage` + `hasPart` 4개 계산기
- `robots.txt`: `Sitemap: https://a01049912497-crypto.github.io/sitemap.xml`
- `sitemap.xml`: 허브 + 1·2·3·4탄 총 5개 URL (`seollal-calc` lastmod 2026-12-27, 나머지 2026-12-26)
- `.nojekyll`: Jekyll 처리 없이 정적 파일 그대로 서빙

## 배포

```bash
git clone https://github.com/a01049912497-crypto/a01049912497-crypto.github.io.git
# index.html · style.css · robots.txt · sitemap.xml · README.md · .nojekyll 복사
git add -A && git commit -m "무료 계산기 허브 페이지 공개 (1·2·3탄 링크·인증 메타·sitemap)"
git push origin main
```

`<계정>.github.io` 이름의 저장소는 첫 푸시 후 `main` 루트에서 GitHub Pages가 자동으로 켜지고 `https://a01049912497-crypto.github.io/` 로 바로 열린다. 별도 `Settings → Pages` 설정은 필요 없다.
