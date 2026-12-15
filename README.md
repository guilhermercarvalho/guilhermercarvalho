### Hi, I'm Guilherme Carvalho

Software engineer focused on **backend, full stack and DevOps**, with a product, operations and architecture mindset. I build distributed systems, integrate and modernize legacy software, and ship multi-tenant SaaS products — from data modeling and APIs to infrastructure and observability.

- **Distributed systems:** transactional outbox, idempotency, DLQ, reconciliation, safe concurrency (`FOR UPDATE SKIP LOCKED`), contracts and observability with OpenTelemetry, Prometheus/Grafana and SLOs.
- **Legacy integration and modernization:** decoupled HTTP bridges, idempotent queues, schema discovery and controlled automation where there is no API.
- **Product and operations:** NestJS, React/Next.js, PostgreSQL, Redis, Docker Compose, Caddy, external storage and backups with tested restore.
- **Open source:** [LibreSign](https://github.com/LibreSign/libresign) (PHP/Nextcloud) and [JobNavigator](https://github.com/vesaias/JobNavigator) (Python).
- **Portfolio and case studies:** [guilhermercarvalho.github.io](https://guilhermercarvalho.github.io) · **Blog:** [guilhermercarvalho.github.io/blog](https://guilhermercarvalho.github.io/blog) · **CV:** [guilhermercarvalho.github.io/cv/en.html](https://guilhermercarvalho.github.io/cv/en.html)
- **Languages:** Portuguese (native) · English (professional)

---

#### Featured — Track Land

Two microservices, one database each, integrated **only through events**: orders and stock. Create order → reserve stock → allocate or backorder → cancel, with idempotent consumers, transactional outbox on both sides, DLQ, reconciliation and reservation expiry. Versioned API (`/v1`), `Idempotency-Key` on writes, OpenAPI per service, CI/CD through GitHub Actions, a nightly performance gate, and Prometheus/Grafana/Alertmanager on top.

→ [Repository](https://github.com/guilhermercarvalho/technical-test_track-land) · [Evaluator guide](https://github.com/guilhermercarvalho/technical-test_track-land/wiki/Guia-do-Avaliador) · [Case study](https://guilhermercarvalho.github.io/#case-track-land)

#### Selected work

| Project | Stack | What it is |
| --- | --- | --- |
| [Track Land](https://github.com/guilhermercarvalho/technical-test_track-land) | NestJS, RabbitMQ, PostgreSQL, Redis, OpenTelemetry | Event-driven order & stock microservices |
| [Multi-tenant SaaS case study](https://guilhermercarvalho.github.io/#case-saas-multi-tenant) | NestJS, Prisma, PostgreSQL, Redis, Next.js, Docker Compose | Scheduling, billing and lean operations — sanitized case |
| [Legacy integration case study](https://guilhermercarvalho.github.io/#case-legacy-integration) | NestJS, Drizzle, PostgreSQL, Zod, Turborepo, FastAPI | Modernizing a production legacy system without source code — sanitized case |
| [Producer–Consumer](https://github.com/guilhermercarvalho/producer-consumer-hid) | React, TypeScript, Python | Interactive concurrency lab around a bounded buffer |
| [Portfolio](https://github.com/guilhermercarvalho/guilhermercarvalho.github.io) | React, Vite, Tailwind, i18next | Bilingual portfolio with case studies, CV and open-source data |
| [Blog](https://github.com/guilhermercarvalho/blog) | Hugo, PaperMod, GitHub Actions | Notes on backend engineering, legacy systems and practice |

#### Toolbox

`TypeScript` `Node.js` `NestJS` `React` `Next.js` `PostgreSQL` `Prisma` `Drizzle` `Redis` `RabbitMQ` `Docker` `Docker Compose` `Kubernetes` `Ansible` `GitHub Actions` `OpenTelemetry` `Prometheus` `Grafana` `Turborepo` `pnpm` `Cloudflare` `Caddy` `Restic` `Java` `Python` `FastAPI` `PHP` `Linux`

#### Open source

- **LibreSign** — implemented the server setup check flow (32 files) and restructured the project's pull request template.
- **JobNavigator** — moved SSRF DNS validation off the asyncio event loop; added a deterministic résumé audit tool; drafted a rootless Podman / HTTPS-first deployment.

[LinkedIn](https://www.linkedin.com/in/guilhermercarvalho/) · [CV](https://guilhermercarvalho.github.io/cv/en.html) · dev.gcarvalho@gmail.com
