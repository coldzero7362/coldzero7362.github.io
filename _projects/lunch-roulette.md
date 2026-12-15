---
title: 점심 룰렛
summary: 오늘 점심 메뉴를 룰렛으로 정해 주는 웹앱입니다. Docker와 Caddy HTTPS 프록시로 직접 서버에 배포했습니다.
order: 2
year: 2026
tags: [PHP, Laravel, Livewire, SQLite]
repo: https://github.com/coldzero7362/lunch-roulette-app
---

## 만든 이유

매일 점심 메뉴를 고르는 고민을 룰렛 한 번으로 끝내고 싶었습니다.

## 작업 과정

- PHP 8.5, Laravel 13, Livewire 4(Flux)와 SQLite로 만들고, 개발과 배포 모두 Docker Compose로 돌립니다.
- 주변 식당은 카카오 로컬 API로 찾습니다. 브라우저 위치 권한이 HTTPS에서만 동작해서, 서버의 공용 Caddy 프록시로 HTTPS를 붙였습니다.
- 공개 서버에 올리는 만큼 보안에 신경 썼습니다. 앱 포트는 내부에만 열고, IP당·전체 요청 제한과 카카오 호출 예산을 두었으며, nonce 기반 CSP로 스크립트 주입을 막았습니다.
- 캐시와 요청 제한은 용량 상한을 둔 Redis에, 세션은 쿠키에 두어 서버 디스크가 차지 않게 했습니다.
