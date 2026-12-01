# e-nowshop

e-nowshop is a microservices-style e-commerce system (Brazilian market: Pix payment, Correios shipping quotes) split across several repositories. This repository, `e-nowshop-api-user`, holds the user service and this overview of the whole project.

Status: academic/study project, not production. It was built for study purposes (part of a university capstone) and is not maintained as a production system.

## Services

| Repository | Responsibility (from the code) |
|---|---|
| [e-nowshop-frontend](https://github.com/GustavoSwDaniel/e-nowshop-frontend) | Vue 3 storefront and admin UI: catalogue, search, cart, checkout (address, Pix payment), profile, employee/manager login, metrics dashboard |
| [e-nowshop-api-user](https://github.com/GustavoSwDaniel/e-nowshop-api-user) | FastAPI. Customer registration, login/refresh (via Keycloak), profile, addresses, phones, password change and recovery by e-mail (SendGrid) |
| [e-nowshop-api-order](https://github.com/GustavoSwDaniel/e-nowshop-api-order) | FastAPI. Shopping cart (MongoDB), Correios shipping quotes, order creation with a Pix payment (Mercado Pago), payment webhook, order listing and status updates, real-time payment notification (PubNub) |
| [e-nowshop-api-invetory](https://github.com/GustavoSwDaniel/e-nowshop-api-invetory) | FastAPI. Products, categories, promotions and image upload to S3; role-protected writes |
| [e-nowshop-api-administrative](https://github.com/GustavoSwDaniel/e-nowshop-api-administrative) | FastAPI. Manager and employee authentication, employee management |
| [e-nowshop-api-metrics](https://github.com/GustavoSwDaniel/e-nowshop-api-metrics) | FastAPI. Aggregated dashboard data (orders, revenue, users, sales per category/state/month) |
| [e-nowshop-models](https://github.com/GustavoSwDaniel/e-nowshop-models) | Shared Python package: SQLAlchemy models (PostgreSQL) and MongoEngine cart document |
| [e-nowshop-payment](https://github.com/GustavoSwDaniel/e-nowshop-payment) | Shared Python package: payment abstraction; Pix through the Mercado Pago API (credit card is only an interface) |
| [e-nowshop-tasks](https://github.com/GustavoSwDaniel/e-nowshop-tasks) | Celery worker (Redis broker) with a task that asks the order API to decrement stock after payment |
| [e-nowshop-worker](https://github.com/GustavoSwDaniel/e-nowshop-worker) | Python Kafka workers: periodically queue expired pending orders to a topic, then cancel them via the order API |
| [enowshop-infra](https://github.com/GustavoSwDaniel/enowshop-infra) | Kubernetes manifests (ingress, Keycloak, PostgreSQL, MongoDB, Kafka/Strimzi, Prometheus values) |
| [golang-message-processor](https://github.com/GustavoSwDaniel/golang-message-processor) | Go RabbitMQ worker that computes "bought together" recommendation metrics |
| [worker-kafka-go](https://github.com/GustavoSwDaniel/worker-kafka-go) | Go study version of the Kafka producer/consumer worker |

`e-nowshop-migrations` is referenced by the infra compose file and the old project list but is not part of this documentation set.

## How the parts communicate

```mermaid
flowchart LR
    FE[frontend] -->|REST| U[api-user]
    FE -->|REST| O[api-order]
    FE -->|REST| I[api-invetory]
    FE -->|REST| A[api-administrative]
    FE -->|REST| M[api-metrics]
    U & A & I & M & O --> KC[Keycloak<br/>JWT]
    U & O & I & A & M --> PG[(PostgreSQL<br/>schema from e-nowshop-models)]
    O --> MG[(MongoDB<br/>cart)]
    O -->|Pix| MP[Mercado Pago]
    MP -->|webhook| O
    O -->|notify| PN[PubNub] --> FE
    O -->|Celery task via Redis| T[tasks] -->|PATCH decrement| O
    W[worker] -->|GET pending orders| O
    W -->|Kafka| W
```

- Services are HTTP/REST APIs that share one PostgreSQL schema through the `e-nowshop-models` package. Authentication is JWT issued by Keycloak (separate clients for users, employees and managers).
- Payment: the order service creates a Pix payment in Mercado Pago; the Mercado Pago webhook marks the order approved, publishes a PubNub message to the frontend and queues a Celery task that calls back the order API to decrement stock.
- Expiry: `e-nowshop-worker` polls `GET /orders?status=pending&expirate=True`, publishes each order to a Kafka topic and a second consumer cancels it with `PATCH /orders/{uuid}/status`.
- Infrastructure manifests in `enowshop-infra` route `api.e-nowshop.com.br/{user,invetory,admin,order,metrics}` to the corresponding services through an nginx ingress.
- The Go worker `golang-message-processor` consumes RabbitMQ messages with a `product_id`; its producer is not in these repositories.

## Limitations of the system as a whole

- Not production-ready: each service ships development defaults in its configuration, and some endpoints have no authorization (for example `/orders` and `/orders/{id}/products/decrement`).
- Credit card payment is not implemented; only Pix.
- The Dockerfiles install `enowshop-models` and `enowshop-payment` from a private package index, so images cannot be built without that index (or without installing the shared packages from their repositories).
- No end-to-end tests or docker-compose for the full stack.

---

# e-nowshop-api-user

## What it is

User service of e-nowshop. Registers customers (in Keycloak and in the database), authenticates them against Keycloak, manages profile data and handles password recovery e-mails through SendGrid.

## Architecture

FastAPI application with a layered layout (`endpoints/users`: controller, service, repository, schema), dependency injection (`dependency-injector`) and a Keycloak domain client in `domain/keycloak`. Data is stored in PostgreSQL (SQLAlchemy async) using models from `e-nowshop-models`; JWTs are verified with the Keycloak public key.

## Tech stack

- Python 3.8, FastAPI, SQLAlchemy 1.4, dependency-injector, python-jose
- Keycloak, SendGrid, PostgreSQL
- Docker, Jenkins pipeline (build, push to a container registry, `kubectl` rollout using `cid/*.yaml`)

## Project structure

```
src/app.py                      application entry point
src/config.py                   environment configuration
src/enowshop/endpoints/users/   controller, service, repository, schemas
src/enowshop/domain/keycloak/   Keycloak client
src/enowshop/domain/sendgrid/   e-mail client
src/enowshop/infrastructure/    DI container, database, repositories
cid/                            Kubernetes deployment and service
Dockerfile, Jenkinsfile
```

## How to run

The `Dockerfile` copies `src/`, installs `requirements.txt` from a private package index and starts `python app.py` (port 8080 is exposed):

```
docker build -t e-nowshop-api-user .
```

Configuration comes from environment variables read in `src/config.py` (database URL, Keycloak URL/realm/client settings, SendGrid key, front-end link, order service URL). A Keycloak server and PostgreSQL are required; see `enowshop-infra` for manifests.

## Endpoints

- `POST /users` register a user
- `POST /user/auth`, `POST /user/refresh/auth` login and token refresh
- `GET /user`, `PATCH /user` current user data and update
- `POST /user/address`, `PATCH /user/address/{address_id}`
- `PATCH /user/phones/{phone_id}`
- `PATCH /user/password` change password
- `POST /user/recovery` request recovery e-mail; `PATCH /user/recovery/password/{recovery_code}` set a new password

## Limitations

- Depends on external Keycloak and SendGrid; there is no local compose setup.
- No automated tests are included.
- Image build requires the private package index described above.
