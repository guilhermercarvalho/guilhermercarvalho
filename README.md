# Hi, I'm Guilherme Carvalho

**Senior backend engineer** working with **TypeScript, Node.js and NestJS** — distributed systems, monorepos and legacy modernization. I build and operate production systems: explicit contracts, idempotent messaging, observability and CI/CD.

Remote from Franca, Brazil (UTC-3). Open to senior remote roles in Brazil and abroad.

## Featured: Track Land

[Track Land](https://github.com/guilhermercarvalho/technical-test_track-land) is my architecture lab: two NestJS microservices with separate databases, integrated only through events.

- Service-order and stock flow with **transactional outbox on both sides**, idempotent consumers, DLQ, reconciliation and reservation expiry
- Safe concurrency with `FOR UPDATE SKIP LOCKED` and an advisory lock per service order
- Client-scoped RBAC, refresh-token rotation with reuse detection and a persistent audit trail
- OpenTelemetry traces, Prometheus/Grafana SLOs, 31 test files (~95% line coverage), Pact, Testcontainers, k6 and 4 GitHub Actions pipelines (CI, E2E, nightly performance, CD)

It is a lab, not a system with real production traffic — the case study on my portfolio covers the trade-offs and limits.

## What I work on

- **Distributed systems:** outbox, idempotency, DLQ, reconciliation, contracts
- **Monorepos:** Turborepo + pnpm, shared Zod contracts, OpenAPI generated and verified in CI, package boundary checks
- **Legacy integration:** decoupled HTTP bridges, idempotent queues in PostgreSQL, controlled UI automation where there is no API
- **Observability and delivery:** OpenTelemetry, Prometheus/Grafana, SLOs, GitHub Actions and GitLab CI

## Toolbox

TypeScript · Node.js · NestJS · PostgreSQL · RabbitMQ · Redis · React · Docker · Ansible · OpenTelemetry · Prometheus · Grafana · GitHub Actions · GitLab CI

## Open source

Merged into third-party repositories:

- [LibreSign/libresign #7070](https://github.com/LibreSign/libresign/pull/7070) — setup check flow (+2,782 / −707)
- [LibreSign/libresign #7072](https://github.com/LibreSign/libresign/pull/7072) — pull request template refactor (+85 / −27)
- [LibreSign/libresign #7086](https://github.com/LibreSign/libresign/pull/7086) — task list ordering in the UI session (+4 / −4)
- [vesaias/JobNavigator #59](https://github.com/vesaias/JobNavigator/pull/59) — keep SSRF DNS validation off the event loop (+95 / −9)

In review or draft: [JobNavigator #62](https://github.com/vesaias/JobNavigator/pull/62), [JobNavigator #60](https://github.com/vesaias/JobNavigator/pull/60), [LibreSign #9960](https://github.com/LibreSign/libresign/pull/9960), [Stremio/stremio-linux-shell #208](https://github.com/Stremio/stremio-linux-shell/pull/208).

## Writing and contact

- Portfolio and case studies: [guilhermercarvalho.github.io](https://guilhermercarvalho.github.io)
- Blog: [guilhermercarvalho.github.io/blog](https://guilhermercarvalho.github.io/blog)
- CV: [Português](https://guilhermercarvalho.github.io/cv/) · [English](https://guilhermercarvalho.github.io/cv/en.html)
- LinkedIn: [linkedin.com/in/guilhermercarvalho](https://www.linkedin.com/in/guilhermercarvalho/)
- Email: dev.gcarvalho@gmail.com
