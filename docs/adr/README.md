# Architecture Decision Records

Short records of decisions that were **not obvious**, written so the reasoning survives the
people who made it. Each one states the context, the decision, and what it cost.

Format is Nygard-style, numbered, append-only: supersede a record rather than editing it
once it is accepted. They sit beside [`docs/architecture.md`](../architecture.md) and
[`docs/gotchas.md`](../gotchas.md), which hold the working rules these records explain.

| # | Title | Status |
|---|---|---|
| [0001](0001-ngmodule-eager-house-style.md) | NgModule declarations and Eager change detection, not Angular 22's defaults | Accepted |
| [0002](0002-queue-selection-service.md) | `QueueSelectionService` is the single source of truth for the selected queue | Accepted |
| [0003](0003-sessionstorage-jwt.md) | The JWT lives in `sessionStorage`, and every route except `/login` is gated | Accepted |
| [0004](0004-absolute-backend-urls.md) | Service URLs are absolute to `:8080`; there is no dev proxy | Accepted |
| [0005](0005-mock-server.md) | A hand-written mock backend for local development without Docker or a JVM | Accepted |
| [0006](0006-behavioural-karma-tests.md) | Behavioural Karma tests against jasmine-spied services | Accepted |
| [0007](0007-bootstrap-from-source.md) | Bootstrap compiled from source, with Angular Material removed | Accepted |

These records were written retrospectively on 2026-12-24, while the reasoning was still
recoverable from the code, [`docs/architecture.md`](../architecture.md) and
[`docs/gotchas.md`](../gotchas.md). The "date decided" line in each says when the decision
was actually taken.
