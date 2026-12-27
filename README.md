# BlueHearts WorkShop — Engineering Notes & Open-Source Showcase

[https://blueheartsworkshop.github.io](https://blueheartsworkshop.github.io)

BlueHearts WorkShop의 공식 GitHub Pages 허브입니다. 공개 오픈소스 프로젝트 7개의 쇼케이스(프레임워크별 설치 스니펫·라이브 데모·문서 링크)와 한/영(KO/EN) 엔지니어링 노트 7편을 제공합니다.

Official GitHub Pages hub for BlueHearts WorkShop — showcasing all 7 public open-source repositories (with per-framework install snippets, live demos, and docs) alongside 7 bilingual (KO/EN) engineering notes.

## Structure / 구성

- `index.html` — 히어로 Featured Note 캐러셀, 엔지니어링 노트 목록, 프로젝트 쇼케이스 (KO/EN 전환 · 라이트/다크 테마 지원)
- `notes/*.html` — 각 오픈소스 프로젝트의 설계 배경과 트러블슈팅을 정리한 엔지니어링 노트 7편
- `sitemap.xml` / `sitemap-site.xml` / `robots.txt` / `llms.txt` — 검색엔진 및 LLM 크롤러용 메타데이터
- `.github/workflows/pages.yml` — `main` 브랜치 푸시 시 `https://blueheartsworkshop.github.io` 자동 배포
