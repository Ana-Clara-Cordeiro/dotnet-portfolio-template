# Project name

One paragraph describing the problem this project solves: who has the problem, why it matters, and how this project addresses it.

## Features

- Feature one
- Feature two
- Feature three

## Architecture

```mermaid
flowchart LR
    client[Client] -->|HTTP| api[API]
    api --> db[(Database)]
```

Short description of the main components and how they interact.

## Tech stack

- .NET 10 / ASP.NET Core
- Database
- Docker and Docker Compose
- Other libraries, frameworks or services the project uses

## Getting started

### Prerequisites

- [Docker](https://docs.docker.com/get-started/get-docker/) with Docker Compose

### Run

```bash
git clone https://github.com/Ana-Clara-Cordeiro/REPOSITORY-NAME.git
cd REPOSITORY-NAME
docker compose up
```

Once the containers are running:

| Service | URL |
| --- | --- |
| API | http://localhost:8080 |
| Swagger UI | http://localhost:8080/swagger |

## Running tests

```bash
dotnet test
```

## API

The API is documented with OpenAPI. With the application running, open the Swagger UI at [http://localhost:8080/swagger](http://localhost:8080/swagger).

## Technical decisions

### Decision title

**Context:** The situation or requirement that called for a decision.

**Decision:** What was chosen, and why.

**Trade-offs:** What is given up with this choice, and which alternatives were considered.

### Another decision title

**Context:** ...

**Decision:** ...

**Trade-offs:** ...

## Roadmap

- [ ] Planned improvement one
- [ ] Planned improvement two

## License

This project is licensed under the [MIT License](LICENSE).
