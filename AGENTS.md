# AGENTS.md

## Tool selection: never use Rovo

Never use Rovo for search, discovery, or any other operation. This includes
Rovo-backed tools and indirect calls through other tools. Use local repository
evidence and native service commands or APIs instead.

This rule applies throughout the repository and must be retained in projects
created from templates. Child instructions cannot relax it.


This repository is the starter template for Newsday Docker-based Express services.
Treat every change as something that may be copied into many future services.

## Core Expectations

- Keep the template generic, production-ready, and easy to rename for a new service.
- Prefer clear conventions over clever shortcuts. A new project should be understandable within a few minutes.
- Keep Docker, local development, documentation, tests, linting, and runtime behavior in sync.
- Do not introduce service-specific business logic, secrets, private credentials, or environment-specific values into the template.
- Preserve unrelated user changes in the working tree.

## Commit Message Conventions

Newsday projects use JIRA smart commits for JIRA/GitHub integration. When a branch name starts with a JIRA ticket key, begin commit subjects with that same ticket key and a colon.

Examples:

- Branch `MIC-140-update-docs` should use commit subjects like `MIC-140: Update service documentation`.
- Branch `ABC-123/fix-api-headers` should use commit subjects like `ABC-123: Fix API header handling`.

If a branch does not include a ticket key, use a concise imperative commit subject and do not invent a ticket key. Keep commit bodies useful for reviewers by including validation commands, deployment notes, or artifact paths when they are relevant to the change.

## When Creating A Real Project From This Template

When this template is copied or renamed for a real service, replace template placeholders immediately. Do not leave generic names, example commands, or unused starter files in place.

Revise at minimum:

- Repository name, package name, service name, Docker image name, Compose service name, container name, and hostname.
- README title, project purpose, ownership, support path, quick start commands, local URLs, deployment notes, and troubleshooting guidance.
- `docs/` files so they describe the real architecture, configuration, development workflow, operations model, testing strategy, and external contracts.
- `docker-compose.yaml` network, volumes, ports, service dependencies, environment variables, health checks, and logging assumptions.
- `Dockerfile` runtime dependencies, system packages, startup command, exposed ports, user permissions, and build arguments.
- `build-image`, `rebuild`, and `start-service` so script names, image repositories, required environment variables, and runtime commands match the real service.
- `.env.example` or the project-specific environment documentation so it lists every required local variable with safe example values.
- `package.json` scripts, dependencies, package metadata, and Node engine assumptions.
- `index.js`, `routes/`, `lib/`, and any starter code so module names, entry points, JSDoc, and behavior match the real service.
- `docs/testing.md` and the test tree so lint, unit, integration, Docker, and regression commands reflect the real validation workflow.
- License, ownership, and security notes if the generated repository uses a different policy than the template.

Remove at minimum:

- Placeholder text such as `express-docker-template`, `example-service`, `newsday/example-service`, `DOCKERHUBUSER/REPO_NAME`, and `local-build` where those values are no longer accurate.
- Unused sample routes, unused middleware, unused environment variables, unused docs sections, inherited template comments, and disabled starter code.
- Any local-only assumptions that do not apply to the generated service.

Before the first handoff of a generated project, run the documented quick start, Docker build, startup path, lint command, and baseline tests. Update README and `docs/` with the exact commands that passed.

## Documentation Standard

Every project created from this template must maintain both:

- A high-level `README.md` for repository entry points, setup, usage, and operational basics.
- A `docs/` directory for deeper technical documentation that does not belong in the README.

### README Requirements

The README should follow common GitHub conventions and stay useful to a new engineer, an operator, and a reviewer. At minimum, include:

- Project name and one-paragraph purpose.
- Runtime requirements, including Node.js version, Docker, Docker Compose, Yarn, and any external services.
- Quick start commands for local development.
- Configuration reference for required and optional environment variables.
- Build, run, rebuild, test, lint, formatting, and Docker commands.
- Expected local URLs, ports, health checks, or CLI entry points.
- Deployment notes, including image naming, tags, build arguments, and environment assumptions.
- Repository structure with short descriptions of important files and folders.
- Testing strategy and how to run focused tests.
- Troubleshooting notes for common Docker, dependency, build, lint, or configuration failures.
- Ownership, support path, and links to any project-specific runbooks.

Keep README examples copy-pastable. When behavior changes, update the README in the same change.

### `docs/` Requirements

Use `docs/` for durable project knowledge that would make the README too long. Recommended files include:

- `docs/architecture.md` for service boundaries, request flow, middleware, dependencies, and runtime diagrams.
- `docs/configuration.md` for environment variables, secrets, Docker build arguments, and deployment-specific settings.
- `docs/development.md` for local workflows, dependency management, debugging, scripts, and common commands.
- `docs/operations.md` for health checks, logging, monitoring, rollback, image promotion, and incident notes.
- `docs/testing.md` for lint, unit, integration, fixture, Docker, and regression testing guidance.
- `docs/api.md` when the service exposes HTTP, queue, file, or data contracts.

Update docs whenever code changes alter behavior, commands, dependencies, configuration, deployment, or operational expectations.

## ESModule Governance

- Author application code as native ESModules. Keep each standalone reusable
  function in its own focused file with a default export and an explicit name.
- Keep CLI entrypoints and request handlers thin; compose reusable source,
  transformation, validation, orchestration and I/O helpers rather than embedding
  them in entrypoint bodies or copying logic between partners.
- Use explicit import paths and preserve clear integration boundaries. Document
  public contracts with Google-style JSDoc, including inputs, outputs, errors,
  side effects and environment/network/filesystem dependencies where relevant.
- Prefer readable, concrete modules over generic frameworks or needless splitting
  of trivial local expressions. Preserve documented CommonJS tooling boundaries
  where required; do not convert unrelated existing code solely for uniformity.

## JavaScript Code Style

All JavaScript and Node configuration code must be authored with durable JSDoc-style documentation.

- Add a top-level JSDoc block to every JavaScript, MJS, and CJS file explaining the file's purpose and main responsibilities.
- Add JSDoc to every public function, middleware, class, constructor-style function, route handler, exported object, and CLI entry point.
- Use standard JSDoc tags such as `@param`, `@returns`, `@throws`, and `@typedef` where they clarify contract boundaries.
- Explain external I/O clearly: HTTP requests and responses, environment variables, filesystem access, Docker-mounted paths, queues, subprocesses, and network calls.
- Prefer clear function signatures and exported names over clever inline behavior.
- Keep inline comments reserved for non-obvious decisions, edge cases, or operational context. Do not use comments that simply repeat the code.

Example:

```js
/**
 * Load the service settings used at startup.
 *
 * @param {NodeJS.ProcessEnv} env Process environment provided by Node.
 * @returns {{env: string, buildVersion: string}} Validated service settings.
 * @throws {Error} When a required setting is missing or malformed.
 * @sideEffects Reads process environment variables.
 */
export function loadSettings(env = process.env) {
  return {
    env: env.ENV || 'local',
    buildVersion: env.BUILD_VERSION || 'local-build'
  };
}
```

## Commenting Standard For All Files

All project files should be as commented as practical using the native commenting syntax for that file type. Comments should be docstring-compatible: structured, durable, and useful to a future maintainer rather than casual notes.

- Add a top-of-file purpose block to source files, scripts, Docker files, Compose files, config examples, and templates.
- For JavaScript files, use JSDoc for modules, exported members, middleware, route handlers, and entry points.
- For languages without docstrings, use structured comments that mirror docstring sections such as `Purpose`, `Usage`, `Environment`, `Inputs`, `Outputs`, `Side Effects`, and `Operational Notes`.
- Comment environment variables, ports, volumes, build arguments, secrets references, external services, filesystem paths, and non-obvious defaults.
- JSON files cannot contain comments; document important package metadata, scripts, and dependency expectations in README and `docs/` instead.
- Keep comments accurate when behavior changes. A stale comment is a bug in the template.
- Prefer comments that explain intent, constraints, safety, and operational behavior. Avoid comments that merely restate syntax.
- Remove inherited template comments that no longer apply when creating a real project.

## Testing And Quality Gates

- Build tests as you work. Do not postpone test design until the end of an implementation unless the user explicitly requests discovery-only work.
- Add or update tests for every behavioral change, bug fix, parser rule, external contract, Docker startup path, and regression-prone edge case.
- Run `npx eslint .` before signing off on source, configuration, or script changes.
- Run the relevant test suite before signing off on work. If no test suite exists yet, document that gap and run the narrowest meaningful substitute such as lint, Docker build, or startup smoke testing.
- Keep tests runnable inside the Docker workflow or document why a host command is required.
- Prefer focused unit tests for pure JavaScript behavior and integration tests for Express, Docker, external services, or API contracts.
- Treat failing tests as part of the work. Diagnose and fix failures caused by the current change before handoff.
- Before handing off a change, run the narrowest meaningful validation and report exactly what passed or could not be run.
- Do not mark work complete when README/docs/tests no longer describe the current behavior.

### Regression Battery

Every generated project must maintain an ongoing regression battery as behavior matures.

- Keep regression tests in a predictable location such as `tests/regression/` or a documented project-specific equivalent.
- Add a regression test whenever fixing a bug that could recur, changing an external contract, adjusting data parsing, or touching a risky integration path.
- Document the regression battery in `docs/testing.md`, including required fixtures, environment variables, external services, and the exact command to run it.
- Keep regression fixtures small, deterministic, and safe to commit. Large or sensitive fixtures must be documented with retrieval instructions instead of checked in.
- Run the relevant regression tests before signing off on changes that touch covered behavior.
- Keep obsolete regression tests current or remove them in the same change that intentionally retires the behavior they protect.

## Version-Controlled Postman Collections

- Every generated service with HTTP/API contracts must maintain an importable Postman Collection v2.1 in `postman/`, committed with its source, plus safe environment examples and documented import/run instructions. Include existing endpoints retrospectively when adopting this standard.
- Treat collections as maintained contract artifacts. Every human or agentic change affecting endpoints, HTTP methods, paths, parameters, request/response bodies, headers, authentication, status codes, error behavior, or configuration used by requests must update affected requests, examples, assertions and environment templates in the same atomic commit. Adding a collection once does not fulfill this ongoing requirement.
- Cover success and relevant failure/access cases, health checks and public contracts. Use variables for service URLs and externally supplied credentials. Never commit secrets, session cookies, tokens or private production data. Keep destructive/provider-mutating requests out of default smoke runs; production execution must be separately opt-in.
- Validate collection/environment JSON and importability, and run relevant assertions against deterministic fixtures or an authorized test environment using a pinned Newman or equivalent runner. Document exact commands, prerequisites and results in `docs/testing.md`; describe HTTP contracts in `docs/api.md`.
- Review collection impact in every change. CI and reviewers must check semantic synchronization as well as schema validity; document why an unaffected change needs no collection edits. A service without HTTP contracts must document that exception rather than invent sample endpoints.

## Docker Template Conventions

- Keep images small, reproducible, and explicit about runtime assumptions.
- Pin or constrain dependencies deliberately; avoid unbounded production dependencies in generated projects.
- Do not bake secrets into Docker images, Compose files, scripts, or committed configuration.
- Use environment variables for deployment-specific values and document each one.
- Keep local Compose behavior distinct from staging and production assumptions.
- Ensure startup scripts fail fast and produce useful logs.
- Keep the Node version, package manager, build command, startup command, exposed ports, and mounted paths synchronized across `Dockerfile`, `docker-compose.yaml`, scripts, README, and `docs/`.

## Shell Script Conventions

- Use `#!/usr/bin/env bash` for Bash scripts.
- Use `set -euo pipefail` for scripts unless there is a documented reason not to.
- Quote paths and variables.
- Prefer `$(...)` command substitution over backticks.
- Validate required environment variables before using them.
- Keep script usage comments accurate and update README command examples when scripts change.

## Dependency Management

- Keep `package.json` understandable and documented for simple services.
- Use `yarn.lock` as the committed dependency lockfile unless a generated project intentionally switches package managers.
- Pin or constrain production dependencies deliberately.
- Remove example dependencies and comments once a real project is created.
- Rebuild the image after dependency changes and verify imports at startup or in tests.

## Definition Of Done

A change is not ready until:

- Code, Docker files, scripts, README, and `docs/` agree with each other.
- Public JavaScript interfaces have useful JSDoc comments.
- New or changed behavior has tests, including regression coverage when the change fixes a bug or protects an established contract.
- Required environment variables and operational assumptions are documented.
- Version-controlled Postman requests, examples, assertions and environment templates match the current HTTP contracts; affected collections were updated in the same atomic commit and relevant checks were run.
- Relevant tests or validation commands have been run.
- The final handoff reports which tests and regression commands passed, failed, or could not be run.
- Template placeholders remain generic or have been intentionally replaced for the generated service.

## Multi-architecture support and standard image builder

- Maintain support for both `linux/amd64` and `linux/arm64` wherever the application's dependencies permit it. Evaluate both architectures when changing dependencies, base images, native modules or runtime behavior; preserve documented compatibility limitations and attempt practical remediation. Never claim ARM64 compatibility from a successful build alone.
- Adopt the applicable Express or Python Docker template's existing `build-image` script. Application agents may change only its image identifier; do not fork its build logic, add helper build scripts, change platform selection or introduce application-specific build workflows. Any necessary deviation requires explicit developer direction and must be recorded; never assume an exception. Common builder improvements belong in the template and must be propagated consistently.
- The standard script builds AMD64 and ARM64 together in one multi-platform Buildx invocation and publishes one image index. Use the existing script to build the candidate, execute the resulting image under ARM64 emulation and verify AMD64 behavior before committing, pushing and opening the application PR. Record actual image/source evidence; emulation does not prove native ARM performance. Keep qualification artifacts distinct from clean stage deployment images.
- If a dependency cannot support ARM64 after practical remediation, document the reason, retain AMD64, and surface the limitation. Do not remove working AMD64 support or silently narrow the shared builder. Preserve stage-first validation, explicit production authorization and infrastructure/proxy deployment gates.

## Canonical service image builds

- Build and publish service images using the `build-image` script packaged with
  that service at the selected source revision. This applies to agents, local
  release work, CI and deployment/build tools, including nested services.
- Invoke that script; do not substitute ad hoc `docker build`, `docker buildx`,
  Compose image builds, or replacement helper scripts for service image builds
  or publication. Preserve its platform, tagging, build-context, metadata and
  publication contracts. Select source revision and target environment explicitly.
- If the script is missing or insufficient, correct the canonical builder and
  applicable service/template first, then use the packaged script. Shared builder
  improvements belong in the canonical template and must be propagated
  consistently; do not fork shared logic in an individual service.
- Exceptions require explicit user authorization and a documented reason and
  scope. Existing alternate commands are migration evidence, not an exception.
  This rule does not itself authorize a build, registry push or runtime deployment.
- Retain this rule in service scaffolds, instruction templates and generated
  projects. Governance-only edits need focused governance validation rather than
  service image builds or publication; disposable test/governance tooling is not
  a substitute service release artifact.
