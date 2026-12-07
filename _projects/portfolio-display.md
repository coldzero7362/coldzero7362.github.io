---
# 작품 하나 = 파일 하나. 파일 이름이 주소가 됩니다 → /projects/portfolio-display/
title: 포트폴리오 전시대
published: false              # 진열장에서 뺌. true 로 바꾸거나 이 줄을 지우면 다시 전시
summary: 지금 보고 계신 이 사이트. Jekyll과 GitHub Pages로 운영합니다.
order: 1                      # 진열장 순서 (작을수록 앞)
year: 2026
role: 기획 · 디자인 · 개발      # (선택) 맡은 역할
tags: [Jekyll, GitHub Pages]  # 사용 기술
repo: https://github.com/coldzero7362/coldzero7362.github.io   # (선택) 저장소
demo: https://coldzero7362.github.io/  # (선택) 데모
# (선택) 스크린샷. 첫 장이 진열장 카드 썸네일이 됩니다
screenshots:
  - src: /assets/img/projects/portfolio-display/home.png
    caption: 첫 화면 (프로필 카드 + 진열장)
---

## 만든 이유

작업한 결과물과 그 과정을 한곳에 모아 보여 줄 전시대가 필요했습니다.

## 작업 과정

- 처음에는 CodeIgniter 4로 만들었다가, 서버 없이 운영하려고 Jekyll로 옮겼습니다.
- 디자인은 고정폭 글꼴 하나와 크림 바탕, 다크 터미널 카드 하나로 정리했습니다.
- 작품마다 상세 페이지를 두도록 작품 목록을 Jekyll 컬렉션으로 바꿨습니다.
