# Backend Data Pipeline Assignment

## Tech Stack
- Flask (Mock Server)
- FastAPI (Pipeline Service)
- PostgreSQL (Database)
- Docker

## Architecture
Flask API → FastAPI Ingestion → PostgreSQL

## Setup Instructions

1. Clone repo
2. Run:
   docker-compose up --build

## Endpoints

### Flask
- GET /api/customers
- GET /api/customers/{id}
- GET /api/health

### FastAPI
- POST /api/ingest
- GET /api/customers
- GET /api/customers/{id}

## Features
- Pagination support
- Upsert logic
- Dockerized services
- API integration

## Testing

- Ingest:
  POST http://localhost:8000/api/ingest

- Fetch:
  GET http://localhost:8000/api/customers