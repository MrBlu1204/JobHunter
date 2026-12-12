
# JobHunter

An open-source job search platform for discovering opportunities, matching resumes with job requirements, and managing applications in one place.

[![JobHunter CI](https://github.com/MrBlu1204/JobHunter/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/MrBlu1204/JobHunter/actions/workflows/ci.yml)

## Overview

JobHunter aims to simplify the job search process by bringing job discovery, resume matching, and application tracking into a single platform.

The project is being developed with a modular architecture, with independently manageable components for the backend, resume processing, frontend, and browser-assisted application workflows.

**Project status:** Active development – early stage.

## Implemented Features

The current Java backend includes:

- User registration and MySQL-based persistence.
- Password hashing using BCrypt.
- JWT-based authentication and authorization.
- Stateless Spring Security configuration.
- Request validation and centralized API exception handling.
- Database schema versioning using Flyway.
- Unit and integration testing.
- MySQL integration testing with Testcontainers.
- Automated build and test workflow using GitHub Actions.

## Planned Features

- Job discovery and aggregation from authorized job sources.
- Resume parsing and structured candidate profiles.
- Resume-to-job-description matching.
- Application tracking and status management.
- React-based web interface.
- Browser extension with user-reviewed application autofill.

Features listed in this section are planned and are not yet implemented.

## Technology Stack

| Component | Technology |
|---|---|
| Backend | Java 17, Spring Boot |
| Database | MySQL 8.4 |
| Persistence | Spring Data JPA |
| Database migrations | Flyway |
| Authentication | Spring Security, JWT |
| Validation | Jakarta Bean Validation |
| Testing | JUnit, Testcontainers |
| Build | Maven |
| CI/CD | GitHub Actions |

Future components are planned to use Python/FastAPI for resume processing and React for the frontend.

## Project Structure

```text
JobHunter/
├── .github/
│   └── workflows/
│       └── ci.yml
├── docs/
│   └── architecture/
├── jobhunter-api/
│   ├── src/
│   │   ├── main/
│   │   └── test/
│   ├── pom.xml
│   └── mvnw
├── docker-compose.yml
├── .env.example
├── CONTRIBUTING.md
├── LICENSE
└── README.md
```

## Getting Started

### Prerequisites

- Java 17
- Docker Desktop or Docker Engine
- Git

### 1. Clone the repository

```bash
git clone https://github.com/MrBlu1204/JobHunter.git
cd JobHunter
```

### 2. Configure environment variables

Copy `.env.example` to `.env` and configure the MySQL credentials.

Use strong local passwords and do not commit `.env` to Git.

### 3. Start MySQL

```bash
docker compose up -d
```

MySQL is configured to run on port `3307`.

### 4. Run the backend

Navigate to `jobhunter-api` and activate the development profile.

Set the following environment variables before starting:

- `SPRING_PROFILES_ACTIVE=dev`
- `MYSQL_PASSWORD` matching your Docker MySQL configuration.
- `JWT_SECRET` containing a strong secret.

Run the application:

```bash
./mvnw spring-boot:run
```

On Windows, use:

```powershell
.\mvnw.cmd spring-boot:run
```

### 5. Run tests

From the `jobhunter-api` directory:

```bash
./mvnw test
```

Docker must be available for Testcontainers-based integration tests.

## Architecture

The project follows a modular approach with clear separation of responsibilities.

See [ADR 0001 – Initial Architecture](docs/architecture/decisions/0001-initial-architecture.md) for the initial architectural decisions.

## Development Practices

- Feature branches and pull requests.
- Automated testing before merging.
- Database migrations through Flyway.
- Externalized configuration and secrets.
- Small, independently testable changes.
- Respect for third-party website terms and authorized data sources.

## Contributing

Contributions, bug reports, and suggestions are welcome.

Please read [CONTRIBUTING.md](CONTRIBUTING.md) before submitting changes.

## License

JobHunter is licensed under the MIT License. See [LICENSE](LICENSE) for details.
