# 4. Service URLs are absolute to :8080; there is no dev proxy

- **Status:** Accepted
- **Date decided:** pre-dates this record; the last-used URLs were corrected on 2026-07-21
- **Date recorded:** 2026-12-24

## Context

The Angular dev server listens on `:4200`. The Spring Boot backend listens on `:8080`.
There is no `proxy.conf.json` and there are no `src/environments/` files.

A relative URL such as `/api/queues/last-used` therefore resolves against `:4200`, not
the backend. That is not hypothetical: `getLastUsedQueue` and `saveLastUsedQueue` were
relative from Phase 1 until 2026-07-21, so the last-used-queue preference never once
worked through the UI.

The sibling dashboard later took the other path: a dev proxy and relative URLs, recorded
in its ADR 0001. This UI kept absolute URLs.

## Decision

Every service URL is absolute to `http://localhost:8080`. `queue.service.spec.ts` pins
those URLs.

The same host is written in a second kind of place: `AuthInterceptor.API_PREFIX` is
`http://localhost:8080/api`. The interceptor attaches the bearer token only to URLs that
start with that prefix. Changing a service URL without the interceptor would send the
request unauthenticated; the 401 would then clear the session and bounce to `/login`,
which reads as a login bug.

The mock backend (`npm run mock`) also listens on `:8080`, so the same absolute URLs
reach either the real API or the stand-in.

## Consequences

- A relative URL is a silent bug against the dev server. Specs that pin the queue URLs
  exist to catch it.
- The base URL lives in each service **and** in `AuthInterceptor.API_PREFIX`. Both have
  to change together.
- Pointing the UI at another host means editing those strings. There is no environment
  file to switch.
- CORS is the backend's concern: the browser calls `:8080` from origin `:4200`.

## Alternatives considered

- **`proxy.conf.json` and relative URLs**, as the notification dashboard does. Rejected
  for this app: the mock and the real backend already share `:8080`, and the absolute
  URLs are now pinned by tests. A proxy would be a second routing story to keep in step.
- **`src/environments/`.** Rejected: the app has one local backend address, and the mock
  reuses it.
