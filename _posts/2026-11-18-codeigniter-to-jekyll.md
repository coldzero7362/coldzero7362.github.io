---
title: CodeIgniter 4에서 Jekyll로 옮기기
work: portfolio-display
tags: [Jekyll, GitHub Pages, CodeIgniter 4]
summary: Docker 위의 CodeIgniter 4 앱으로 시작한 전시대를 GitHub Pages용 Jekyll 정적 사이트로 옮겼습니다.
---

> 예시 글입니다. 실제 경험과 생각으로 고쳐 써 주세요.

## 무엇을 했나

처음에는 Docker 위에서 도는 CodeIgniter 4 앱으로 전시대를 만들었습니다. 같은 날 이것을 Jekyll 정적 사이트로 옮기고 GitHub Pages로 배포했습니다.

- 프로필 카드와 작품 목록을 `_data/profile.yml`, `_data/works.yml` 로 분리
- 픽셀 로고를 `_includes/wordmark.html` 에서 SVG로 그림
- 로컬 미리보기는 `docker compose up -d` 한 줄로 유지

## 왜 옮겼나

서버 없이 저장소에 올리기만 하면 배포되는 구조가 전시대에는 더 맞다고 판단했습니다.

## 다음에 할 일

1. 작품 상세 페이지
2. 작업 과정을 남기는 작업 일지 (지금 이 글)
