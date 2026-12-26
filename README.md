# go-kafka

[![CI](https://github.com/AJackTi/go-kafka/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/AJackTi/go-kafka/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

A Go HTTP service that turns task commands into events and publishes them to Kafka.

It is a learning project, partway through a move to event sourcing. [What works today](#what-works-today) says what runs and what is still a design.

## How it works

```mermaid
flowchart LR
    Client -->|POST, PUT, DELETE /api/v1/tasks| API[Gin HTTP API]
    API --> UseCase[Task use case]
    UseCase --> Bus[Event bus]
    Bus --> Kafka[(Kafka topic<br/>eventStore_Task)]
```

Each command becomes one event: `TASK_CREATED_V1`, `TASK_UPDATED_V1` or `TASK_DELETED_V1`. The service creates the topic at startup when `INIT_TOPICS` is `true`.

## Quick start

You need Go 1.26.12 or newer and Docker with the Compose plugin.

Start one Kafka broker and run the service:

```bash
docker compose up -d kafka0
go run ./cmd/app
```

If the service reports `connection refused`, Kafka is still starting. Wait a few seconds and run it again.

In another terminal, create a task:

```bash
curl -X POST http://localhost:8000/api/v1/tasks \
  -H 'Content-Type: application/json' \
  -d '{"title":"Write README","name":"docs","status":"Doing"}'
```

Then read the event back from Kafka:

```bash
docker exec kafka0 kafka-console-consumer \
  --bootstrap-server kafka0:29092 \
  --topic eventStore_Task --from-beginning --max-messages 1
```

You get a JSON array holding one event. `Data` is the base64-encoded payload:

```json
[{"EventID":"81a6eff4-…","AggregateID":"712452d9-…","EventType":"TASK_CREATED_V1","AggregateType":"Task","Version":0,"Data":"eyJ0aXRsZSI6…","Metadata":null,"Timestamp":"2026-12-26T11:01:46Z"}]
```

Stop Kafka with `docker compose down`.

## API

| Method | Path | Result |
| --- | --- | --- |
| `POST` | `/api/v1/tasks` | Publishes `TASK_CREATED_V1` |
| `PUT` | `/api/v1/tasks/:id` | Publishes `TASK_UPDATED_V1` |
| `DELETE` | `/api/v1/tasks/:id` | Publishes `TASK_DELETED_V1` |
| `GET` | `/api/v1/tasks` | Placeholder, returns an empty string |
| `GET` | `/healthz` | Liveness check |
| `GET` | `/metrics` | Prometheus metrics |
| `GET` | `/swagger/index.html` | API docs, off when `APP_ENV` is `production` |

## What works today

| Part | Status |
| --- | --- |
| Publishing task events to Kafka | Works |
| Versioned event envelope and command handler, in `internal/eventstream` and `internal/task` | Written and tested, not yet used by the HTTP API |
| MySQL event store and transactional outbox | Designed, not implemented |
| Kafka consumer, in `internal/subscription` | Written, disabled in `internal/app/app.go` |
| Reading tasks back | Not implemented |

Until the new command handler is connected, every request gets a new aggregate ID, so events for the same task are not linked by `AggregateID`. [ADR 0001](docs/adr/0001-event-sourcing-and-transactional-outbox.md) explains the problem and the planned design.

## Configuration

Defaults are in [`config/config.yml`](config/config.yml), and environment variables override them. [`.env.example`](.env.example) lists the variables. The `make` targets load `.env` if it exists; `go run` does not.

| Variable | Default | Purpose |
| --- | --- | --- |
| `HTTP_PORT` | `8000` | Port the API listens on |
| `BROKERS` | `localhost:9092` | Kafka brokers, separated by commas |
| `INIT_TOPICS` | `true` | Create the topic at startup |
| `TOPIC_PREFIX` | `eventStore` | First part of the topic name |
| `PARTITIONS` | `3` | Partitions for a new topic |
| `MYSQL_URL` | local MySQL | Required by validation, used only by `cmd/migrate` for now |

## The rest of the Compose file

`docker-compose.yml` also defines a second broker, Kafka UI, Schema Registry, Kafka Connect, Logstash, Elasticsearch, Kibana and MongoDB, for experiments with moving events between systems. The quick start does not need them. Its passwords are for local use only.

## Development

```bash
make test
```

`make help` lists the other targets. CI also runs linting, vulnerability checks and container checks.

## License

[MIT](LICENSE). The file keeps the original copyright notice from Evrone.
