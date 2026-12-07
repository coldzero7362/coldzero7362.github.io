---
title: 작업 일지(Devlog) 기능 추가
work: portfolio-display
tags: [Jekyll, Liquid]
summary: _posts 폴더에 마크다운 파일을 넣으면 작업 일지가 되고, 머리말의 work 값으로 작품 상세 페이지와 연결됩니다.
---

> 예시 글입니다. 실제 경험과 생각으로 고쳐 써 주세요.

## 글 쓰는 법

`_posts/YYYY-MM-DD-영문-제목.md` 파일을 만들고 맨 위에 머리말을 적습니다.

```yaml
---
title: 글 제목
work: portfolio-display      # _projects/ 의 작품 파일 이름. 없으면 작품 연결 없이 올라감
tags: [Jekyll, Liquid]       # 쓴 기술이나 주제
summary: 목록에 보일 한 줄 요약
---
```

## 작품과 연결되는 방식

- 작품 상세 페이지 아래에 Devlog 칸이 생기고 이 글이 들어갑니다.
- 진열장 카드에 `log N` 표시가 붙습니다.
- 작업 일지 목록의 작품별 묶음에 이 글이 들어갑니다.
- 글 아래에 같은 작품의 다른 기록이 날짜순으로 보입니다.
