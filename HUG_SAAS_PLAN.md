# Hug SaaS - Task Plan

A ridiculous but well-architected Rust SaaS service for distributing hugs.

## Architecture

### Core Components
- **REST API** (Axum or Actix) for hug endpoints
- **Database** (Postgres + Sqlx) for hug metrics and accounts
- **Auth** (JWT-based) for hug accounts
- **Rate Limiting** (Redis) per subscription tier
- **Logging** (Tracing) for hug analytics

### API Endpoints
- `POST /api/v1/hugs` — Request a hug
- `GET /api/v1/hugs/balance` — Check remaining hugs
- `GET /api/v1/hugs/history` — View hug receipt history
- `POST /api/v1/auth/register` — Create account
- `POST /api/v1/auth/login` — Get JWT token

### Tiers
- **Free**: 5 hugs/day
- **Pro**: Unlimited hugs, priority queue, custom emoji
- **Enterprise**: Dedicated hug support line (email)

## Tasks

### Phase 1: Foundation
- [ ] Initialize Rust project with Cargo
- [ ] Set up Axum/Actix boilerplate
- [ ] Create database schema (users, hugs, subscription_tiers)
- [ ] Set up migrations
- [ ] Implement basic auth (registration, login, JWT)

### Phase 2: Core API
- [ ] Implement hug endpoint (`POST /api/v1/hugs`)
- [ ] Add rate limiting middleware
- [ ] Implement balance endpoint (`GET /api/v1/hugs/balance`)
- [ ] Implement history endpoint (`GET /api/v1/hugs/history`)
- [ ] Add logging/tracing

### Phase 3: Monetization
- [ ] Add subscription tier system
- [ ] Implement Stripe integration (optional, for real payments)
- [ ] Add tier-based rate limiting
- [ ] Create billing endpoints

### Phase 4: Deployment
- [ ] Dockerize the service
- [ ] Set up CI/CD (GitHub Actions)
- [ ] Deploy to Fly.io or Railway
- [ ] Add monitoring

### Phase 5: Polish
- [ ] Write comprehensive tests
- [ ] Add API documentation (OpenAPI/Swagger)
- [ ] Performance optimization
- [ ] Error handling improvements

## Tech Stack
- **Language**: Rust
- **Web Framework**: Axum (lightweight) or Actix (battle-tested)
- **Database**: PostgreSQL + Sqlx
- **Auth**: jsonwebtoken + bcrypt
- **Rate Limiting**: Redis + redis-rs
- **Logging**: tracing + tracing-subscriber
- **Async Runtime**: Tokio
- **Testing**: tokio-test, sqlx-test-macros

## Notes
- Keep API responses simple and JSON
- Each hug response includes: `{ emoji: "🫂", timestamp: "...", hug_id: "..." }`
- Make it idempotent (same request = same result)
- Plan for scale (even though it's a joke project, it should be built right)
