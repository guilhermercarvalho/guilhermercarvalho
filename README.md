### Hi, I'm Guilherme Carvalho 👋

Backend engineer focused on **distributed systems** — the ones that keep behaving when a
message is delivered twice, the broker restarts, or a reservation expires.

Most of my work is TypeScript/NestJS on top of PostgreSQL and RabbitMQ, including the
unglamorous parts: transactional outbox, idempotency keys, dead-letter queues and
reconciliation, safe concurrency (`FOR UPDATE SKIP LOCKED`), scoped RBAC, refresh-token
rotation and an audit trail.

- 🔭 Open source: [LibreSign](https://github.com/LibreSign/libresign) (PHP/Nextcloud) and [JobNavigator](https://github.com/vesaias/JobNavigator) (Python)
- 🧪 Observable by default: OpenTelemetry, Prometheus/Grafana, SLOs — tested with Testcontainers, Pact contracts and k6 gates in CI
- 🌐 Portfolio: [guilhermercarvalho.github.io](https://guilhermercarvalho.github.io) · Blog: [guilhermercarvalho.github.io/blog](https://guilhermercarvalho.github.io/blog)
- 💬 Portuguese (native) · English (professional)

---

#### Featured — Track Land

Two microservices, one database each, integrated **only through events**: orders and
stock. Create order → reserve stock → allocate or backorder → cancel, with idempotent
consumers, transactional outbox on both sides, DLQ, reconciliation and reservation
expiry. Versioned API (`/v1`), `Idempotency-Key` on writes, OpenAPI per service, CI/CD
through GitHub Actions, a nightly performance gate, and Prometheus/Grafana/Alertmanager
on top.

→ [Repository](https://github.com/guilhermercarvalho/technical-test_track-land) · [Evaluator guide](https://github.com/guilhermercarvalho/technical-test_track-land/wiki/Guia-do-Avaliador)

#### Selected work

| Project | Stack | What it is |
| --- | --- | --- |
| [Track Land](https://github.com/guilhermercarvalho/technical-test_track-land) | NestJS, RabbitMQ, PostgreSQL, Redis, OpenTelemetry | Event-driven order & stock microservices |
| [Producer–Consumer](https://github.com/guilhermercarvalho/producer-consumer-hid) | React, TypeScript, Python | Interactive concurrency lab around a bounded buffer |
| [RESTful Students API](https://github.com/guilhermercarvalho/ufms-tdsoft-restful-students) | TypeScript, Swagger, Docker | Documented REST API for student data |
| [Portfolio](https://github.com/guilhermercarvalho/guilhermercarvalho.github.io) | React 18, Vite, Tailwind, i18next, PWA | This site — bilingual, dark mode, GA4, GitHub Pages |
| [Blog](https://github.com/guilhermercarvalho/blog) | Hugo, PaperMod, devcontainer | Notes on backend engineering and practice |

#### Toolbox

`TypeScript` `Node.js` `NestJS` `PostgreSQL` `RabbitMQ` `Redis` `Docker` `Podman`
`OpenTelemetry` `Prometheus` `Grafana` `GitHub Actions` `Java` `Python` `PHP` `Ansible` `Linux`

#### Open source

- **LibreSign** — implemented the server setup check flow (32 files) and restructured the project's pull request template
- **JobNavigator** — moved SSRF DNS validation off the asyncio event loop; added a deterministic résumé audit tool; drafted a rootless Podman / HTTPS-first deployment

📫 [LinkedIn](https://www.linkedin.com/in/guilhermercarvalho/) · [CV](https://guilhermercarvalho.github.io/cv/guilherme-carvalho-cv-en.pdf) · dev.gcarvalho@gmail.com
