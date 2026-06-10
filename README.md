# Ecom API Test Suite

![API Tests](https://github.com/debjyotidas/newman-api-tests/actions/workflows/api-tests.yml/badge.svg)

Automated API test suite for a sample e-commerce API ([DummyJSON](https://dummyjson.com)), built with **Postman + Newman** and run in **CI/CD via GitHub Actions**. The same suite runs on every push, on every pull request, on a daily schedule, and on demand — producing a shareable HTML report each time.

## What this project demonstrates

- Authoring API tests as a Postman collection and running them headlessly with Newman (no GUI)
- Chaining requests by passing runtime data between them (auth token, captured product ID)
- Writing meaningful assertions (status codes, response time, response body fields)
- Treating the test suite as a real project: declared dependencies, a named run script, version-pinned installs
- A complete GitHub Actions CI pipeline with scheduled API health monitoring and uploaded test reports

## Tech stack

| Tool | Purpose |
|------|---------|
| Postman | Authoring the collection and tests |
| Newman | Running the collection from the command line |
| newman-reporter-htmlextra | Generating a readable HTML report |
| GitHub Actions | Running the suite automatically in CI |

## Test coverage

The collection runs 4 requests with 8 assertions, exercising a realistic auth-then-act flow:

1. **Login** — `POST /auth/login`, asserts `200`, captures the access token into an environment variable.
2. **Get Profile** — `GET /auth/me`, uses the captured token to assert the authenticated profile is returned.
3. **Get Products** — `GET /products`, asserts `200`, response time under 2000 ms, that products exist, and a known product title; captures the first product's ID.
4. **Get Single Product** — `GET /products/{id}`, asserts `200` and that the returned product ID matches the one captured earlier (an end-to-end data chain).

## Running locally

Requires [Node.js](https://nodejs.org) (v20 recommended).

```bash
# 1. Clone the repo
git clone https://github.com/debjyotidas/newman-api-tests.git
cd newman-api-tests

# 2. Install dependencies (exact versions from the lock file)
npm ci

# 3. Run the suite
npm run test:api
```

This runs the collection against the environment, prints the results to the console, and writes an HTML report to `reports/report.html`.

## Continuous integration

The workflow at [`.github/workflows/api-tests.yml`](.github/workflows/api-tests.yml) runs the suite on:

- **`push`** and **`pull_request`** to `main` — catching breakage as soon as code lands
- **`schedule`** (daily at 06:00 UTC) — acting as a lightweight health check on the API
- **`workflow_dispatch`** — a manual "Run workflow" button

Each run installs dependencies with `npm ci`, executes `npm run test:api`, and uploads the HTML report as a build artifact (even when tests fail, so failures can be investigated). A failed assertion causes Newman to exit non-zero, which marks the run red automatically.

## Project structure

```
newman-api-tests/
├── .github/workflows/api-tests.yml   # CI pipeline
├── Ecom Api.postman_collection.json  # The tests
├── Ecom.postman_environment.json     # Environment variables
├── package.json                      # Project manifest + test:api script
├── package-lock.json                 # Pinned dependency versions
└── .gitignore                        # Excludes node_modules/ and reports/
```

---

*Built as a hands-on portfolio project to demonstrate API test automation and CI/CD fundamentals.*
