# Docker Project: Flask + Redis Visit Counter

A simple multi-container app. A Flask web app counts page visits and stores the count in Redis. Both run in Docker using Docker Compose.

## Tech stack
- Python (Flask)
- Redis
- Docker and Docker Compose
- GitHub Actions (builds the image on every push)

## Run it
```bash
git clone https://github.com/YOUR_USERNAME/docker-project.git
cd docker-project
docker compose up --build
```
Open http://localhost:5000 and refresh the page. The counter goes up each time.

Health check: http://localhost:5000/health

## Stop it
```bash
docker compose down
```

## Project structure
```
.
├── app.py
├── requirements.txt
├── Dockerfile
├── docker-compose.yml
└── .github/workflows/docker.yml
```
