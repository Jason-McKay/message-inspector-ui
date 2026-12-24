# 6. Behavioural Karma tests against jasmine-spied services

- **Status:** Accepted
- **Date decided:** 2026-07-21, when the smoke specs were replaced
- **Date recorded:** 2026-12-24

## Context

The first specs only checked that a component constructed. That missed the bugs this UI
actually had: a destructive button wired straight to the service, bypassing the confirm
modal; a last-used URL that never left the dev server; a route queue that lost to the
restored preference.

The mutating API reports business failure as HTTP 200 with `success: false`. A spec that
only covers the Observable error path would miss that.

## Decision

The suite is behavioural. Component specs run against **jasmine-spied services**, not
`HttpClientTestingModule`. Each component is covered for success, body-level failure
(`success: false` on a 200) and HTTP-level failure.

Destructive actions carry **template-level** specs that click the rendered button. A spec
that calls `showDeleteConfirm()` directly still passes when the button is rewired to
`deleteMessage()`. The same applies to the modal's Cancel output: a stale `(cancel)`
binding compiles as a native DOM listener, so a spec clicks the rendered Cancel.

`queue.service.spec.ts` pins the absolute backend URLs. `app-routing.module.spec.ts`
asserts that every URL the app navigates to matches a route — component specs mock
`Router`, which records a `navigate()` to a URL matching nothing without complaint.

Karma + Jasmine stay for now. The Jasmine that runs is karma-jasmine's (`jasmine-core`
^4.1.0), so the root `jasmine-core` / `@types/jasmine` stay on 4.6. Forcing Jasmine 5+
fails the run. Vitest is the way forward, not a newer Jasmine under Karma.

CI runs `npx ng test --watch=false --browsers=ChromeHeadless` after lint.

## Consequences

- A regression that bypasses the confirm modal fails the suite, even if the handler
  methods still work.
- Specs do not exercise `HttpClient` in the components; the services own the URLs, and
  the queue service spec pins them.
- Karma is deprecated. Staying on it is a known cost, accepted until a Vitest migration.

## Alternatives considered

- **Smoke tests only.** Rejected: they stayed green while delete skipped the modal and
  while `/messages/:queueName` was missing.
- **`HttpClientTestingModule` in every component spec.** Rejected: the components depend
  on services, and the interesting failures are `success: false` and HTTP errors, which
  spies can return directly.
- **Upgrade Jasmine under Karma.** Rejected: karma-jasmine 5.1.0 is the final release and
  resolves Jasmine 4. Forcing 5+ reports the router's internal `NoMatch` rejections as
  unhandled.
