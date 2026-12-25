# aura-server v2 (Node.js + PostgreSQL + WebSocket)

기존 `aura-server` (`sol's rng:whale` v1.2.2)의 **모든 API와 게임 규칙을 100% 호환**하면서 새롭게 설계한 서버 전용 백엔드입니다. 게임 프런트엔드/UI는 포함하지 않습니다.

## 주요 문서
- [기존 분석 · API 호환 표 · WebSocket 명세](./docs/API_COMPATIBILITY.md)
- [기존 `data.json` 백업 및 PostgreSQL 마이그레이션](./docs/MIGRATION_AND_BACKUP.md)
- [무료 클라우드 배포 가이드 (Neon/Supabase + Render Free)](./docs/DEPLOYMENT_FREE.md)

## 빠른 실행 명령어
```bash
# 의존성 설치
npm install

# 서버 빌드 (dist-server/index.js + migrations 복사)
npm run build:server

# 서버 실행 (DATABASE_URL 필요)
npm start

# 개발 실행
npm run dev

# 스키마 마이그레이션만 실행
npm run migrate

# 기존 data.json 사전 점검 / 실제 이전
npm run migrate:json -- ./data.json --dry-run
npm run migrate:json -- ./data.json

# PostgreSQL JSON 백업
npm run backup:db
```

## 로컬 Docker 실행 (PostgreSQL 16 포함)
```bash
docker compose up --build
```
