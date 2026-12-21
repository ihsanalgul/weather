# Weather Service

[![CI](https://github.com/ihsanalgul/weather/actions/workflows/ci.yml/badge.svg)](https://github.com/ihsanalgul/weather/actions/workflows/ci.yml)

A Spring Boot REST service that returns the current weather for a city. It wraps the [Weatherstack](https://weatherstack.com) API and adds validation, rate limiting, caching and monitoring, and runs as three container replicas with Docker Compose.

## What it does

- `GET /v1/api/weather/{city}` returns the current weather report for a city.
- Reports are stored in a database. A stored report younger than 30 minutes is served from the database; an older or missing one is fetched again from Weatherstack.
- Responses are cached in memory with Spring's caching abstraction.
- Requests are limited with [Resilience4j](https://resilience4j.readme.io/docs): 10 requests per minute (see `application.yml`). Above that the API answers `429`.
- Input is validated (blank and numeric city names are rejected) and errors are mapped to clear HTTP responses.
- The API is documented with OpenAPI. Swagger UI: `/swagger-ui/index.html`.

## Architecture

```
client -> Spring Boot API (3 replicas, ports 9997-9999)
              |-- Resilience4j rate limiter
              |-- Spring cache -> H2 database (reports < 30 min old)
              `-- Weatherstack API (when data is missing or stale)

Prometheus (9090) scrapes /actuator/prometheus on each replica -> Grafana (3000)
```

## Run it locally

You need Docker and a free [Weatherstack](https://weatherstack.com) API key.

```bash
cp .env.example .env        # then put your own key in .env
docker compose up --build
```

| What | Where |
| --- | --- |
| API (3 replicas) | http://localhost:9997, :9998, :9999 |
| Example request | `curl http://localhost:9997/v1/api/weather/Rotterdam` |
| Swagger UI | http://localhost:9997/swagger-ui/index.html |
| Prometheus | http://localhost:9090 |
| Grafana | http://localhost:3000 (default login `admin` / `admin`; change it outside local use) |

The free Weatherstack plan allows 250 requests per month and only supports HTTP.

## Configuration

Secrets are read from environment variables or a local `.env` file. `.env` is git-ignored; `.env.example` shows the variables.

| Variable | Meaning |
| --- | --- |
| `API_URL` | Weatherstack endpoint |
| `API_KEY` | Your Weatherstack access key |

## Build and test

```bash
./mvnw verify
```

GitHub Actions runs the same command on every push and pull request.

## Tech stack

- Java 17 (container image: OpenJDK 19), Spring Boot 3.0, Spring Web, Spring Data JPA, Hibernate, H2
- Resilience4j (rate limiting), Spring Cache
- springdoc OpenAPI / Swagger UI
- Micrometer, Prometheus, Grafana
- Maven, Docker, Docker Compose, GitHub Actions
