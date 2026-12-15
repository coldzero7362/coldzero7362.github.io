# display
포트폴리오 전시를 위한 전시대

## 구조

GitHub Pages + Jekyll. `main` 브랜치가 https://coldzero7362.github.io/ 로 배포된다.

| 파일 | 내용 |
|---|---|
| `_data/profile.yml` | 프로필 카드 (이름, 픽셀 로고 글자, 명령줄, 소개, 링크) |
| `_projects/*.md` | 작품 하나당 파일 하나. 앞부분(제목·연도·기술·저장소/데모·스크린샷), 본문(작업 과정). `/projects/<파일이름>/` 상세 페이지가 생긴다 |
| `assets/img/projects/<작품>/` | 작품 스크린샷 (저장소에 둘 때. 보통은 R2 — 아래 "이미지 올리기") |
| `_posts/YYYY-MM-DD-제목.md` | 작업 일지 글. 머리말 `work: <작품 파일 이름>` 으로 작품과 연결 |
| `blog/index.html` | 작업 일지 목록 (전체 / 작품별) |
| `projects/index.html` | 작품 목록 (`/projects/`). 카드는 `_includes/cabinet.html` 을 홈과 같이 쓴다 |
| `_drafts/*.md` | 작업 일지 초안. 사이트에 올라가지 않는다. 다 쓰면 날짜를 붙여 `_posts/` 로 옮긴다 |
| `_includes/head-meta.html` | 탭 제목·설명·공유 카드(OG)·canonical·JSON-LD·파비콘·RSS 링크 |
| `404.html`, `favicon.svg` | 없는 주소 안내 페이지, 파비콘 |
| `assets/css/main.css` | 스타일 (테마의 style.css와 겹치지 않게 main.css) |
| `assets/img/profile.jpg` | 프로필 사진 (없으면 이니셜 표시) |
| `_includes/wordmark.html` | 픽셀 로고 SVG 생성 (글리프: `_data/glyphs.yml`) |
| `DESIGN.md` | UI 디자인 기준 |

`/feed.xml`(RSS)과 `/sitemap.xml`은 `jekyll-feed`, `jekyll-sitemap` 플러그인이 만든다. 작품 머리말에 `published: false`를 넣으면 진열장에서 빠진다.

## 작품 추가하기

`_projects/portfolio-display.md`를 복사해 새 이름으로 저장하고 내용을 바꾼다. `order`가 진열 순서, `screenshots` 첫 장이 진열장 썸네일과 공유 이미지가 된다.

## 이미지 올리기 (Cloudflare R2)

이미지는 저장소에 넣지 않고 R2 버킷에 올린다. 저장소(공개)에 파일과 기록이 쌓이지 않는다. 사이트에 보이는 이미지는 어디에 두든 공개라는 점은 같다.

처음 한 번:

1. Cloudflare 대시보드 → R2 → 버킷 만들기 (예: `cykim-images`)
2. 버킷 → Settings → Public access 에서 `r2.dev` 주소를 켜거나, Cloudflare에 연결한 도메인이 있으면 Custom Domain 을 붙인다
3. 그 공개 주소를 `_config.yml` 의 `image_host` 에 적는다 (끝의 `/` 는 있어도 없어도 된다)

이미지 추가:

1. 버킷에 `<작품 파일 이름>/<이미지>` 경로로 올린다 (예: `lunch-roulette/home.png`). 대시보드에 끌어다 놓으면 된다
2. 작품 머리말에 그 경로만 적는다

```yaml
screenshots:
  - src: lunch-roulette/home.png
    caption: 첫 화면
```

작업 일지 본문에는 전체 주소를 적는다: `![설명](https://<image_host>/blog/글-이름/그림.png)`.
16:10, 한 장 300KB 이하(WebP·JPG)를 권장한다.

## 작업 일지 쓰기

`_posts/2026-12-05-영문-제목.md` 파일을 만들고 맨 위에 머리말을 적는다. `work`에 작품 파일 이름(예: `portfolio-display`)을 적으면 그 작품 상세 페이지의 Devlog 칸과 진열장 카드의 `log N`에 잡힌다.

```yaml
---
title: 글 제목
work: portfolio-display
tags: [Jekyll]
summary: 목록에 보일 한 줄 요약
---
```

## 웹에서 편집하기 (Pages CMS)

https://app.pagescms.org 에 GitHub로 로그인하고 이 저장소를 열면 작업 일지, 작품, 프로필 카드를 웹 화면에서 쓰고 고칠 수 있다. 저장하면 바로 커밋되고 GitHub Pages가 다시 배포한다. 편집 칸 설정은 `.pages.yml`.

## 로컬 미리보기

```bash
docker compose up -d    # http://<서버IP>:8001
```
