# Local PostgreSQL with Docker

Start the local Postgres container for the app:

```bash
docker compose -f docker/docker-compose.yml --env-file docker/.env up -d --build
```

Confirm the container is running:

```bash
docker ps --filter name=postgres_db
```

If you need to inspect startup logs:

```bash
docker logs postgres_db --tail 100
```

Then ensure your app `.env.local` uses the matching connection string:

```bash
DATABASE_URL="postgres://user:password@localhost:5432/dev_db"
```

And make sure the auth URLs are valid:

```bash
BETTER_AUTH_URL="http://localhost:3000"
NEXT_PUBLIC_APP_URL="http://localhost:3000"
```
