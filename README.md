# BlueHearts WorkShop — Tech Blog & Showcase

[https://blueheartsworkshop.github.io](https://blueheartsworkshop.github.io)

BlueHearts WorkShop의 공식 GitHub Pages 사이트입니다. 현재는 오픈소스 프로젝트 쇼케이스와 기술 블로그 오픈 예고 페이지로 구성되어 있으며, 추후 Astro / Starlight 등으로 본격 블로그를 확장할 수 있도록 깔끔한 GitHub Actions 배포 파이프라인을 미리 세팅해 두었습니다.

Official GitHub Pages site for BlueHearts WorkShop — currently serving as our bilingual (KO/EN) open-source showcase and tech blog landing page, ready to expand into a full static blog (e.g. Astro or Starlight) via the existing GitHub Actions Pages workflow.

## Expanding to a Full Blog / 블로그 확장 방법

1. 이 저장소에 Astro(또는 Starlight/Next.js static export) 프로젝트를 초기화합니다.
2. `.github/workflows/pages.yml`의 `build` job에 빌드 단계를 추가하고 `actions/upload-pages-artifact@v3`의 `path`를 빌드 산출물(`dist` 등)로 변경합니다.
3. `main` 브랜치에 푸시하면 `https://blueheartsworkshop.github.io`로 자동 배포됩니다.
