# User Service

Microservice for managing user profiles, active status, and payment cards.

## How to Build and Run

1. Create a `.env` file from `.env.example`:
   ```bash
   cp .env.example .env
   ```

2. Generate a 256-bit Base64 JWT secret and set the same value in `JWT_SECRET` and `DOCKER_JWT_SECRET` across all services (API Gateway, User Service, Authentication Service etc.):
   ```bash
   openssl rand -base64 32
   ```

3. Build and start the service with PostgreSQL and Redis:
   ```bash
   docker compose up --build -d
   ```

## Environment Variables
See `.env.example` for details:
- `SERVER_PORT`, `DOCKER_HOST_PORT` - application port
- `DB_URL`, `DB_USERNAME`, `DB_PASSWORD` (and `DOCKER_DB_*`) - PostgreSQL connection settings
- `REDIS_HOST`, `REDIS_PORT` (and `DOCKER_REDIS_*`) - Redis connection settings
- `JWT_SECRET` / `DOCKER_JWT_SECRET` - Base64-encoded 256-bit JWT secret
- `INTERNAL_SERVICE_SECRET` / `DOCKER_INTERNAL_SERVICE_SECRET` - secret header for internal endpoints (min 32 chars)
- `ADMIN_USER_ID`, `ADMIN_NAME`, `ADMIN_SURNAME`, `ADMIN_EMAIL` - initial admin profile