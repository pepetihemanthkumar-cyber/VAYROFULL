# Contributing to VAYRO

Thank you for your interest in contributing to **VAYRO** — a cloud-native vehicle rental and fleet lifecycle management platform built with Java 21, Spring Boot 3.4.3, Spring Cloud, React 19, Vite 6, and PostgreSQL.

## Table of Contents
- [Code of Conduct](#code-of-conduct)
- [Development Setup](#development-setup)
- [Branching Strategy](#branching-strategy)
- [Commit Conventions](#commit-conventions)
- [Testing & Build Verification](#testing--build-verification)
- [Pull Request Process](#pull-request-process)
- [Reporting Bugs & Requesting Features](#reporting-bugs--requesting-features)

## Code of Conduct
All contributors are expected to follow the [Code of Conduct](CODE_OF_CONDUCT.md).

## Development Setup

### Prerequisites
- **Java 21 LTS** (Temurin or OpenJDK)
- **Apache Maven 3.9+**
- **Node.js 20+** and **npm**
- **PostgreSQL 16+** (or Docker for containerized setup)

### Clone & Configure
```bash
git clone https://github.com/pepetihemanthkumar-cyber/VAYROFULL.git
cd VAYROFULL
cp .env.example .env
```
Populate `.env` with your local development values. **Never commit `.env` files, credentials, tokens, or database dumps.**

### Project Layout
- `backend/vayro-backend/` — Maven multi-module Spring Boot backend:
  - `eureka-server` (`:8761`)
  - `api-gateway` (`:8080`)
  - `user-service` (`:8081`)
  - `vehicle-service` (`:8082`)
  - `booking-service` (`:8083`)
  - `notification-service` (`:8084`)
- `frontend/` — React 19 + Vite 6 + Tailwind CSS SPA (`:5173`)
- `docs/` — Architecture, migration SQL, and review documentation

## Branching Strategy
- `main` is the primary branch and triggers production deployment on push.
- Do not commit directly to `main`. Create a descriptive branch from `main`:
  - `feat/<short-description>` — New features
  - `fix/<short-description>` — Bug fixes
  - `docs/<short-description>` — Documentation improvements
  - `chore/<short-description>` — Tooling, hygiene, or dependency updates
  - `ci/<short-description>` — GitHub Actions or workflow changes
  - `refactor/<short-description>` — Code restructuring without behavior changes
  - `test/<short-description>` — Adding or updating automated tests

## Commit Conventions
Follow [Conventional Commits](https://www.conventionalcommits.org/):

```text
<type>(<scope>): <short imperative summary>
```

Examples:
- `feat(booking): add SSE reconnection backoff`
- `fix(users): harden email-verified authorization expression`
- `docs(repo): add contribution guidelines and PR template`
- `ci(pr): validate backend tests and frontend build on pull requests`
- `chore(repo): ignore Eclipse/STS metadata`

## Testing & Build Verification
Before opening a pull request, run the same checks enforced by the pull request CI workflow (`.github/workflows/pr-ci.yml`):

```bash
# Backend Maven test suite (all 6 microservice modules)
mvn -f backend/vayro-backend/pom.xml test -B

# Frontend production build
npm --prefix frontend run build
```

Note: The frontend currently does not include a configured `lint` or automated unit test script in `frontend/package.json`. Please verify your UI changes manually and check the browser console for errors.

## Pull Request Process
1. Rebase or merge the latest `main` into your branch if needed.
2. Keep pull requests focused on a single concern or issue.
3. Fill out the [Pull Request Template](.github/PULL_REQUEST_TEMPLATE.md) completely.
4. Reference related issues using `Closes #<issue-number>` where applicable.
5. Ensure the **Pull Request CI** workflow passes on GitHub.
6. Pull requests do **not** deploy to Google Cloud Run; deployment runs only after changes are merged into `main`.

## Reporting Bugs & Requesting Features
- Open a [Bug Report](.github/ISSUE_TEMPLATE/bug_report.yml) or [Feature Request](.github/ISSUE_TEMPLATE/feature_request.yml) using GitHub Issues.
- **Do not** report security vulnerabilities in public issues — see [SECURITY.md](SECURITY.md).
