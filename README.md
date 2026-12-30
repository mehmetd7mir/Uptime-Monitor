# Uptime Monitor

**Status — Design stage.** This repository currently documents the project plan. The monitoring and alerting services have not been implemented yet.

Uptime Monitor will check HTTP endpoints and notify a Telegram chat when a service goes down or recovers. The first target will be the readiness endpoint of [Installment Service](https://github.com/mehmetd7mir/installment-service).

## What should trigger an alert?

A single timeout can be transient. The monitor will track consecutive failures for each endpoint and send an alert only when its state changes.

| Observation | Expected action |
| --- | --- |
| One or two failed checks | Record the failures and keep the previous state |
| Third consecutive failure | Mark the endpoint down and publish one outage event |
| Another failure during the same outage | Record the check without another alert |
| First successful check after an outage | Mark the endpoint up and publish one recovery event |

## Planned architecture

- **Monitor service** — A Spring Boot REST API will register endpoints, schedule HTTP checks and store results in PostgreSQL.
- **Alert service** — A second Spring Boot service will consume status changes from Kafka and send Telegram notifications. It will track event IDs to suppress duplicates and route repeatedly failing events to a dead-letter topic.

## First end-to-end test

Run both services locally with Docker Compose. Register a test endpoint, interrupt it for four checks, then restore it. Verify that the history contains all checks and the chat receives one outage notification and one recovery notification.

The next milestones are integration tests with Testcontainers, CI with GitHub Actions and a Grafana dashboard for availability and response times using Prometheus metrics.
