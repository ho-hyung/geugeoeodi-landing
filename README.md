# 그거어디 Landing

[그거어디](https://geugeoeodi.app) 앱 공식 랜딩 페이지 소스.

순수 HTML/CSS 정적 사이트이며, Vercel 에 Hobby 플랜으로 배포됩니다.

## 구조

```
.
├── index.html       # 메인 랜딩
├── privacy.html     # 개인정보처리방침
├── terms.html       # 이용약관
├── og-image.png     # 소셜 공유용 1200×630 이미지
└── vercel.json      # Vercel 보안 헤더 / 캐시 설정
```

## 로컬 프리뷰

```bash
open index.html                    # 파일로 직접
# 또는 간단한 정적 서버
python3 -m http.server 8080        # → http://localhost:8080
```

## 배포

Vercel 대시보드에서 Import → Root Directory = `./` → 자동 빌드 없음(순수 정적).
커스텀 도메인은 `geugeoeodi.app`.

## 향후 교체 대상

- `index.html` 의 `href="#"` × 4 — 앱 스토어 승인 후 실제 URL 주입 + `aria-disabled` 제거
- `data-role="screenshot-placeholder"` 휴대폰 프레임 3개 — 실제 스크린샷 이미지로 교체
