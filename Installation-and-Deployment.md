# Installation and Deployment

## 1. Overview

Qaryati supports local development and containerized deployment using Docker and Docker Compose.

The deployment configuration provides a reproducible environment for running the backend application and PostgreSQL database.

## 2. System Requirements

- Node.js
- npm
- Git
- Docker
- Docker Compose
- PostgreSQL

## 3. Clone the Repository

    git clone https://github.com/Batool222/Qaryati.git
    cd Qaryati

## 4. Install Dependencies

    npm install

## 5. Environment Configuration

Create a local .env file using the provided .env.example template.

The required environment variables include:

| Variable | Purpose |
|---|---|
| PORT | Application port |
| DATABASE_URL | PostgreSQL connection URL |
| JWT_SECRET | JWT authentication secret |
| POSTGRES_PASSWORD | Database password |

Real credentials must not be committed to GitHub.

The JWT secret should contain at least 32 characters.

## 6. Local Development

Start the PostgreSQL database:

    docker compose up -d db

Apply database migrations:

    npx prisma db migrate

Start the development server:

    npm run dev

## 7. Build the Application

Compile the TypeScript source code:

    npm run build

Run the compiled application:

    npm run start

## 8. Docker Deployment

The repository includes a Dockerfile and Docker Compose configuration.

The Docker environment consists of:

- Backend application container.
- PostgreSQL database container.
- Persistent database volume.
- Database health check.
- Environment-based configuration.
- Automatic database migrations before application startup.

Build and start the containers:

    docker compose up -d --build

Check container status:

    docker compose ps

View application logs:

    docker compose logs app

## 9. Deployment Verification

Verify that the application is running by requesting the health endpoint:

    GET /api/v1/health

Expected response:

    {
      "success": true,
      "message": "Qaryati API is running",
      "status": "healthy"
    }

## 10. Automated Testing

Run the automated test suite:

    npm test

The latest documented execution reported 114 successful tests across six test files.

## 11. Database Persistence

PostgreSQL uses a persistent Docker volume to preserve database records.

Deleting the database volume may permanently remove stored data.

Database migrations are included in the repository to support reproducible database setup.

## 12. Deployment Benefits

- Consistent development environments.
- Simplified dependency management.
- Reproducible database configuration.
- Application and database isolation.
- Persistent database storage.
- Easier application setup.

## 13. Production Considerations

For production deployment, additional measures should include:

- HTTPS configuration.
- Secure environment variables.
- Restricted database exposure.
- Database backups.
- Centralized monitoring.
- Appropriate CORS configuration.
- Production-specific security hardening.

## 14. Deployment Files

- [Dockerfile](https://github.com/Batool222/Qaryati/blob/main/Dockerfile)
- [Docker Compose](https://github.com/Batool222/Qaryati/blob/main/docker-compose.yml)
- [Environment Template](https://github.com/Batool222/Qaryati/blob/main/.env.example)
- [Database Migrations](https://github.com/Batool222/Qaryati/tree/main/migrations)
- [Project README](https://github.com/Batool222/Qaryati/blob/main/README.md)

## Navigation

[Back to Home](Home)