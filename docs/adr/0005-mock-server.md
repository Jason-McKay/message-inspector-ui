# 5. A hand-written mock backend for local development without Docker or a JVM

- **Status:** Accepted
- **Date decided:** 2026-08-28
- **Date recorded:** 2026-12-24

## Context

The UI talks to a Spring Boot API that itself needs ActiveMQ Artemis and Redis. Most of
the frontend's error handling is unreachable in normal development: a 502 means stopping
a real broker, `{"success": false}` on an HTTP 200 means contriving a broker-side
failure, and the ADMIN-only 403 means logging in twice.

The mutating endpoints return **HTTP 200 even when the operation failed**, with the
outcome in the body. Absence of a message or of a last-used preference is an empty 200,
not a 404. A mock that is merely plausible would hide those shapes.

## Decision

`mock-server/` is a zero-dependency `node:http` stand-in, started with `npm run mock` on
`:8080`. It reproduces the real contract:

- login, queue names, last-used, message list/detail, resend, delete, move-to-DLQ
- the 200-with-`success:false` envelope on mutating calls
- empty 200 for absence
- a body-less 401 for a missing or expired token, and a body-less 403 for a USER delete
- 502 / 400 / 500 for transport and server faults

A control panel at `/__mock` forces each endpoint into its failure modes. Mutations are
real in memory: delete removes the message, move-to-DLQ relocates it. A **Reject
double-encoded paths** toggle answers 400 to a path segment containing `%25`, which is
the shape of the `%253A` bug.

The mock is hand-written against the backend. If the two disagree, the backend is right.

## Consequences

- The UI can be developed and walked through every failure branch with no Docker, Redis,
  broker or JVM.
- The mock adds nothing to the Angular build and needs no `npm ci` of its own.
- Contract drift is a manual check. After backend changes, re-read the envelope, the
  ADMIN-only endpoints, and whether 401/403 carry bodies.
- Absolute service URLs (ADR 0004) keep working, because the mock binds the same `:8080`.

## Alternatives considered

- **Always run the real stack.** Rejected as the only option: several UI branches cannot
  be reached without breaking a broker or logging in as two users.
- **Generate the mock from OpenAPI.** Rejected: the interesting contract details are the
  200-with-failure envelope, empty 200s, and body-less 401/403, which a generic stub
  would not reproduce.
