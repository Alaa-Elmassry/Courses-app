# Learning Platform Demo

A fully containerized 3-tier learning platform application built with React.js, FastAPI, and PostgreSQL using Docker & Docker Compose.

### Project Screenshots
- Frontend UI:
![Frontend](./images/frontend-ui.jpeg)





## Architecture

- **Frontend**: React.js (Port 3000)
- **Backend**: Python FastAPI (Port 8000)
- **Database**: PostgreSQL (Port 5432)

Each service runs inside its own container and communicates through an internal Docker network.

## Features

- View all courses
- Add new courses
- Delete courses
- RESTful API
- Fully containerized using Docker Compose

## Running the Application

```bash
# Build and start all services
docker-compose up --build

# Run in detached mode
docker-compose up -d --build

# Stop all services
docker-compose down

# Stop and remove volumes
docker-compose down -v
```

## Access the Application

- Frontend: http://localhost:3000
- Backend API: http://localhost:8000
- API Docs: http://localhost:8000/docs

## Database Credentials

- Database: learning_platform
- User: admin
- Password: admin123

## Tech Stack

- React.js
- FastAPI
- PostgreSQL
- Docker & Docker Compose
