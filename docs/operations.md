# Operations

## Purpose

This document records the operational assumptions shipped by the template. Generated services should replace these notes with production-specific runbooks, dashboards, alerts, and rollback steps.

## Health And Readiness

The template exposes:

- `GET /` as a simple HTML readiness page.
- `GET /api` as a starter JSON availability response.

Generated services should add a real health check if they depend on databases, queues, APIs, mounted files, or other runtime resources.

## Logging

`lib/logger.mjs` writes Winston logs to stdout with timestamp, hostname, severity, and JSON formatting by default. `LOG_PRETTY=on` enables local pretty printing. Container platforms should collect stdout/stderr logs.

`morgan('dev')` logs HTTP requests in development-friendly format. Generated services may replace this with structured request logging when needed.

## Deployment

`build-image` publishes a dual-platform index using an environment/source-SHA/UTC tag. Set `REPO_NAME` explicitly. Stage builds must match origin/stage; deploy the verified index digest after qualification.

The Docker build accepts `ENV` and `BUILD_VERSION`. Non-local builds run webpack during image creation and should start through `node --run start`.

## Rollback

The template does not define a deployment platform. Generated services should document:

- Where image tags are deployed.
- How to identify the currently running tag.
- How to roll back to the prior tag.
- Which smoke checks must pass after rollback.

## Incident Notes

Keep service-specific incident response notes outside this template until a real service exists. Once generated, document contacts, log locations, dashboards, alert names, external dependencies, and known failure modes.

## Multi-architecture build contract

The default publication path builds AMD64 and ARM64 together. Stage builds require a clean checkout matching origin/stage, with feature branches based on the canonical release baseline. Use unique build tags and deploy the verified index digest; local OCI/load checks are explicitly separate from publication. See [multi-architecture guide](multiarch.md) for inputs, stage promotion, failure handling and contract tests.


### Nested Docker contexts

`BUILD_CONTEXT` and `BUILD_DOCKERFILE` optionally select an existing repository
context and Dockerfile. Relative values resolve from the packaged `build-image`
directory, so callers do not depend on their current shell directory. Defaults
remain that directory and its `Dockerfile`. Both inputs must stay inside the
selected Git checkout; Dockerfile symlinks are refused. Buildx platform, clean
source, explicit environment, tagging, publication and verified-result contracts
remain unchanged. Do not copy or fork the shared builder for a nested service.

For a service under `vectorization-service/` whose CPU Dockerfile copies shared
repository contracts, the invocation shape is:

```bash
ENV=prod REPO_NAME=newsday/example-service BUILD_CONTEXT=.. BUILD_DOCKERFILE=Dockerfile.cpu ./vectorization-service/build-image
```

This is an input example, not publication authorization or a completed build.
The focused mocked Docker/Git contract suite covers nested resolution and rejects
out-of-checkout, missing and symlink Dockerfiles before invoking Docker.
