
# AITravelGlobe Production Deployment

## Run Production Stack

docker-compose up --build -d

Access:
http://localhost

## Services
- FastAPI Backend (Gunicorn + Uvicorn)
- PostgreSQL Database
- Nginx Reverse Proxy
- Node Frontend Container
