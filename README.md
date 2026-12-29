# Diffvera · Backend

**AI code review for GitHub pull requests, checked against your team's own architecture rules.**

![Java](https://img.shields.io/badge/Java-25-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.0-6DB33F?logo=springboot&logoColor=white)
![Spring AI](https://img.shields.io/badge/Spring%20AI-Gemini-8E75B2?logo=googlegemini&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Flyway-4169E1?logo=postgresql&logoColor=white)

Frontend: [diffvera-frontend](https://github.com/dennisikechukwu/diffvera-frontend) · Live: https://diffvera.vercel.app

Install the Diffvera GitHub App on a repository and every pull request gets a review: real issues, explained, and grounded in the changed code and the rules your team has written.

## How it works

```mermaid
flowchart LR
    GH["GitHub pull request"] -->|"signed webhook"| W["Webhook + idempotency"]
    W --> D["Fetch and filter diff"]
    D --> R["Gemini review<br/>(structured output)"]
    Rules["Versioned architecture rules"] --> R
    R --> F["Findings + feedback"]
    F --> UI["Nuxt dashboard"]
```

## Highlights

- **GitHub App integration:** installation onboarding, repository sync and GitHub sign-in.
- **Reliable webhooks:** signature verification and idempotency keys, so each event is processed once.
- **Focused reviews:** diffs are fetched from GitHub and cleaned before review, and Gemini returns structured findings.
- **Team rules:** architecture rules are versioned per repository and applied in every review.
- **Feedback loop:** developers leave feedback on each finding, and every review run is stored.
- **Secure by default:** JWT in an HttpOnly cookie, configurable CORS and a consistent error contract.

## Tech stack

Java 25 · Spring Boot 4 · Spring Security (OAuth2 client) · Spring Data JPA · PostgreSQL · Flyway · Spring AI · Gemini · Springdoc OpenAPI · Docker

## Run locally

Start PostgreSQL, set the GitHub App, OAuth and `GEMINI_API_KEY` values read by `src/main/resources/application.yaml`, then:

```bash
./mvnw spring-boot:run
```

The API runs on http://localhost:8080.

## Author

Built by [Dennis Ikechukwu](https://github.com/dennisikechukwu) · [dennislab.me](https://www.dennislab.me)
