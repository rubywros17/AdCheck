# 배포 구성

EC2 t4g.micro(Ubuntu 24.04 arm64): Caddy(443, Let's Encrypt 자동) → backend → postgres 17. main push 시 Actions가 arm64 이미지를 GHCR에 올리고 SSH로 재시작한다.

**비밀값 위치:** 앱 비밀값(DB·Gemini·Vision)은 EC2의 `/opt/adcheck/.env`(chmod 600, `.env.example` 참고)에만 있다. GitHub Secrets에는 SSH 접속 정보만 있다.

**첫 배포 순서**
1. EC2에서 `bash bootstrap.sh` 실행 → 재접속
2. `.env`를 `/opt/adcheck/.env`로 올리고 `chmod 600`
3. 배포 전용 공개키를 `~/.ssh/authorized_keys`에 추가, GitHub Secrets·Variables 등록
4. Actions에서 `deploy-backend` 수동 실행(workflow_dispatch)

> ⚠️ 첫 기동 때 Flyway V4가 28MB CSV를 메모리에 올림. OOM으로 죽으면 로컬에서 pg_dump한 덤프를 pg_restore로 넣고 다시 up
