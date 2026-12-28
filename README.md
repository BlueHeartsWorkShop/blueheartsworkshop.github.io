# BlueHearts WorkShop — Engineering Notes & Open-Source Showcase

[https://blueheartsworkshop.github.io](https://blueheartsworkshop.github.io)

BlueHearts WorkShop의 공식 GitHub Pages 허브입니다. 공개 오픈소스 프로젝트 **14개**의 쇼케이스(프레임워크별 설치 스니펫·라이브 데모·문서 링크)와 한/영(KO/EN) 엔지니어링 노트 **17편**(인포그래픽 SVG 67종 포함)을 제공합니다.

Official GitHub Pages hub for BlueHearts WorkShop — showcasing all **14** public open-source repositories (with per-framework install snippets, live demos, and docs) alongside **17** bilingual (KO/EN) engineering notes featuring 67 custom infographic SVGs.

## Structure / 구성

- `index.html` — 히어로 Featured Note 캐러셀(17편), 엔지니어링 노트 목록, 프로젝트 쇼케이스(14개) (KO/EN 전환 · 라이트/다크 테마 지원)
- `notes/*.html` — 각 오픈소스 프로젝트의 설계 배경·트러블슈팅·비교표·메트릭 스트립을 정리한 엔지니어링 노트 17편
- `assets/notes/*/*.svg` — 한/영 전환 및 공용 아키텍처 인포그래픽 SVG 67종
- `sitemap.xml` / `sitemap-site.xml` / `robots.txt` / `llms.txt` / `feed.xml` — 검색엔진·RSS·LLM 크롤러용 메타데이터
- `.github/workflows/pages.yml` — `main` 브랜치 푸시 시 `https://blueheartsworkshop.github.io` 자동 배포
