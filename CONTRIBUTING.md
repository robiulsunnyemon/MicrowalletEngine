# Contributing to MicrowalletEngine

Thank you for considering contributing to **MicrowalletEngine**! This project is an open-source distributed digital wallet engine built with **Spring Boot** microservices, **FastAPI**, **RabbitMQ**, **PostgreSQL**, **MongoDB**, and **Redis**.

---

## Getting Started

### Prerequisites
- **Java 21** & **Maven** (or use the included `./mvnw` wrapper in each service)
- **Python 3.11+** & **Poetry** (for `kyc-verification`)
- **Docker** & **Docker Compose** (recommended for running the full stack)

### Local Setup
1. **Fork** the repository on GitHub and **clone** your fork:
   ```bash
   git clone https://github.com/<your-username>/MicrowalletEngine.git
   cd MicrowalletEngine
   ```
2. **Create your `.env` file** from `.env.example`:
   ```bash
   cp .env.example .env
   ```
   Fill in your local credentials and API keys (never commit `.env`).
3. **Run the stack** with Docker Compose:
   ```bash
   docker-compose up --build
   ```

---

## How to Contribute

1. **Check existing issues** or open a new issue to discuss major changes before starting work.
2. **Create a branch** from `main`:
   ```bash
   git checkout -b feat/short-description
   ```
   Use prefixes like `feat/`, `fix/`, `docs/`, `refactor/`, or `test/`.
3. **Follow commit message conventions** (Conventional Commits):
   - `feat(wallet): add daily transfer limit check`
   - `fix(auth): handle expired refresh tokens`
   - `docs(readme): clarify docker setup steps`
4. **Test your changes** locally before opening a Pull Request.
5. **Open a Pull Request** against `main` with a clear description of what changed and why.

---

## Areas Where Contributions Are Welcome
- Unit & integration tests for Java microservices and `kyc-verification`
- OpenAPI / Swagger documentation across services
- Fraud detection rules and rate-limiting improvements
- Observability (Prometheus / Grafana / OpenTelemetry)
- Bug fixes and documentation improvements

Thank you for helping improve MicrowalletEngine!
