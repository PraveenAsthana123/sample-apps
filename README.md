# sample-apps

> Purpose: NOT DOCUMENTED in package.json. Add a one-line description.

> Generated from the repository code on 2026-12-24. Facts only; items marked NOT DOCUMENTED / NOT RUN were not found or not executed.

## At a glance

| Item | Status |
|---|---|
| Pages found | 0 |
| API routes found | 0 |
| Database | none detected |
| Local AI (Ollama) referenced in code | no |
| Tests present | yes |
| CI workflow | no |
| Dockerfile | no |
| Lockfile | NO LOCKFILE |
| Install + build (this audit) | INSTALL FAILED |
| Tailwind in dependencies | no |

## Technology stack

- **grunt** ^1.0.1: NOT DOCUMENTED
- **grunt-aws-s3** ^0.14.5: NOT DOCUMENTED
- **grunt-cloudfront-invalidate** ^1.0.1: NOT DOCUMENTED
- **grunt-contrib-clean** ^1.1.0: NOT DOCUMENTED
- **grunt-contrib-copy** ^1.0.0: NOT DOCUMENTED
- **grunt-contrib-watch** ^1.0.0: NOT DOCUMENTED
- **grunt-template** ^1.0.0: NOT DOCUMENTED

Full table with runtime, CI and schema: [docs/TECH_STACK.md](docs/TECH_STACK.md).

## Architecture

Context and container views: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md). Role views (solution, enterprise, security, GRC, strategy): [docs/architecture/](docs/architecture/).

### Request flow

```mermaid
flowchart LR
  B[Browser] --> P[Next.js page] --> R[API route]
```

More: [docs/FLOWCHARTS.md](docs/FLOWCHARTS.md) and [docs/SEQUENCE_DIAGRAMS.md](docs/SEQUENCE_DIAGRAMS.md).

## Run it

```bash
npm install
```

Default URL: NOT DOCUMENTED (no -p in scripts)

## Configuration

No environment variables found in code.


## Pages


## API routes

None found.

## Known gaps

- No lockfile: builds are not reproducible.
- No CI workflow.
- Security review, load test and accessibility audit: NOT RUN.

## License

Private repository. No licence granted.
