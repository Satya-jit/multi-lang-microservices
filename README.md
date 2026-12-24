# multi-lang-microservices

One small app, three backends. I wrote the same service in Go, Java
and Python to compare how each stack feels to build, containerise
and run side by side, with a React frontend in front.

## Layout
- `backend-go/` — Go service (main.go, Dockerfile)
- `backend-java/` — Java service (Maven, src/, Dockerfile)
- `backend-python/` — Python service (app.py, Dockerfile)
- `frontend-react/` — React frontend served by nginx
- `docker-compose.yml` — local stack
- `docker-compose.prod.yml` — production-flavoured variant

## Run it
```bash
docker compose up --build
```

## Notes
Learning project — the point was the comparison, not the app.
