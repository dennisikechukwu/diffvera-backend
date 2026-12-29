# Diffvera Backend

Spring Boot API for Diffvera, an AI code reviewer for GitHub pull requests. It reviews pull requests, spots potential issues and checks changes against each team's architecture rules, with explanations grounded in the code.

The Nuxt frontend is in the [Diffvera frontend repository](https://github.com/dennisikechukwu/diffvera-frontend).

## What it does

- **GitHub App integration:** installation onboarding, repository sync and GitHub sign-in
- **Webhooks:** signature verification, dispatching and idempotency keys so each event is processed once
- **Diffs:** fetches pull request diffs from GitHub and filters out noise before review
- **AI review:** runs Gemini reviews with structured output and stores each run's findings, with user feedback on findings
- **Architecture rules:** versioned rules per repository, applied during review
- **Auth:** JWT in an HttpOnly cookie, with configurable CORS
- Consistent error responses, OpenAPI docs and Actuator health checks

## Tech stack

Java 25 · Spring Boot 4 · Spring Security (OAuth2 client) · Spring Data JPA · PostgreSQL · Flyway · Spring AI · Gemini · Maven · Docker

## Run locally

Start PostgreSQL, then set the GitHub App, OAuth and Gemini values that `src/main/resources/application.yaml` reads from the environment, and run:

```bash
./mvnw spring-boot:run
```

The API runs on port 8080.
