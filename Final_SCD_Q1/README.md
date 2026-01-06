# Microservices Application

This is a containerized microservices application consisting of an API Gateway, Auth Service, Patient Service, Doctor Service, Appointment Service, and Notification Service.

## Services

- **API Gateway** (Port 4000): Entry point for all requests, proxies to other services.
- **Auth Service** (Port 4001): Handles user authentication.
- **Patient Service** (Port 4002): Manages patient data.
- **Doctor Service** (Port 4003): Manages doctor information.
- **Appointment Service** (Port 4004): Handles appointment booking.
- **Notification Service** (Port 4005): Sends notifications.

## CI/CD

The project uses GitHub Actions for automated building and pushing of Docker images.

- On push to `main` branch, workflows automatically build and push images to GitHub Container Registry (ghcr.io).
- Images are tagged with `latest` and the commit SHA.

## Setup and Running

Ensure Docker and Docker Compose are installed.

1. Clone the repository.
2. Run `docker-compose pull` to pull the latest images from the registry.
3. Run `docker-compose up -d` to start all services.
4. The services will be available on their respective ports.

For local development:
- Run `docker-compose up --build -d` to build locally.

## Management

- **Start services**: `docker-compose up -d`
- **Stop services**: `docker-compose down`
- **View logs**: `docker-compose logs`
- **Pull latest images**: `docker-compose pull`

## Testing

Use tools like curl or Postman to test the endpoints through the API Gateway at `http://localhost:4000`.

Examples:
- GET /health: Check gateway health
- GET /auth/health: Check auth service
- GET /doctors: Get list of doctors
- POST /appointments: Book an appointment (requires JSON body with userId, doctorId, date)

## Inter-Service Communication

Services communicate internally using Docker service names (e.g., `auth-service:4001`). All external access is through the API Gateway.