# display
포트폴리오 전시를 위한 전시대

## 구조

GitHub Pages + Jekyll. `main` 브랜치가 https://coldzero7362.github.io/portfolio_display/ 로 배포된다.

| 파일 | 내용 |
|---|---|
| `_data/profile.yml` | 프로필 카드 (이름, 픽셀 로고 글자, 명령줄, 소개, 링크) |
| `_works/*.md` | 작품 하나당 파일 하나. 앞부분(제목·연도·기술·저장소/데모·스크린샷), 본문(작업 과정). `/works/<파일이름>/` 상세 페이지가 생긴다 |
| `assets/img/works/<작품>/` | 작품 스크린샷 |
| `assets/css/main.css` | 스타일 (테마의 style.css와 겹치지 않게 main.css) |
| `assets/img/profile.jpg` | 프로필 사진 (없으면 이니셜 표시) |
| `_includes/wordmark.html` | 픽셀 로고 SVG 생성 (글리프: `_data/glyphs.yml`) |
| `DESIGN.md` | UI 디자인 기준 |

## 작품 추가하기

`_works/portfolio-display.md`를 복사해 새 이름으로 저장하고 내용을 바꾼다. `order`가 진열 순서, `screenshots` 첫 장이 진열장 썸네일이 된다.

## 로컬 미리보기

```bash
docker compose up -d    # http://<서버IP>:8001
```
