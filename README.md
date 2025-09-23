# Test Assignment - FastAPI + MySQL

## Run locally with Docker Compose

1. Copy repository.
2. `docker-compose up --build`
3. Open http://localhost:8000/docs for Swagger UI

## CI / Docker Hub
- Add secrets `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN` in GitHub repo settings.
- Push to `main` to trigger CI.

## Helm
- Update `helm-chart/values.yaml` with your Docker Hub repo.
- `helm install myapp ./helm-chart`

## Notes
- The app uses SQLAlchemy + pymysql. Change `DATABASE_URL` env var as needed.
- For tests you can switch DB to SQLite by changing DB_URL in `app/db.py`.
