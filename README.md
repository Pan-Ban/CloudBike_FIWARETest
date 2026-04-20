# CloudBike Backend

FIWARE backend for the CloudBike project — Orion-LD context broker
and MongoDB, deployed via Docker Compose.

## Prerequisites

- Docker 24+ with Compose v2
- Port 1026 available on the host

## Usage

    docker compose up -d       # start stack
    docker compose ps          # check health
    docker compose logs -f     # follow logs
    docker compose down        # stop stack
    docker compose down -v     # stop and delete all data

## Smoke test

    curl http://localhost:1026/version