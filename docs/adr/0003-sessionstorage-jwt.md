# 3. The JWT lives in sessionStorage, and every route except /login is gated

- **Status:** Accepted
- **Date decided:** 2026-07-22, with the login flow
- **Date recorded:** 2026-12-24

## Context

The backend issues a short-lived JWT (~1 hour) from `POST /api/auth/login`. The UI has to
keep that token across a page refresh inside the tab, attach it to API calls, and send
the user back to login when it expires.

The sibling dashboard (`notification-dashboard-ui`) later chose an in-memory token, so a
reload signs the user out. This UI made the opposite trade-off: a refresh within the tab
stays signed in, and closing the tab signs out.

## Decision

- `AuthService` stores `{token, username, roles}` in `sessionStorage` under `mi.auth`.
  A corrupt entry reads as "no session" rather than throwing out of every getter.
- `authGuard` is a functional `CanActivateFn` on every route except `/login`. It returns
  a `UrlTree` for `/login` rather than calling `navigate()`, so the Router cancels the
  original navigation and redirects in one step.
- `AuthInterceptor` attaches `Authorization: Bearer …` only to URLs starting with
  `http://localhost:8080/api`, and skips the login call. A 401 on anything else clears
  the session and navigates to `/login`.

The in-memory token plus a refresh endpoint is deliberately deferred. `sessionStorage` is
readable by any script on the page; that is accepted because the token is short-lived and
a 401 bounces to login.

ADMIN-only actions (delete, move-to-DLQ) are enforced **server-side**. `AuthService.hasRole()`
is not called from any component or template, so a USER currently discovers the restriction
as an error toast.

## Consequences

- A refresh within the tab stays signed in. Closing the tab signs out.
- An expired token self-corrects: the next API 401 clears the session and returns to
  `/login`.
- There is no refresh flow. After about an hour the next call gets a 401 and the user
  signs in again.
- Role-based hiding of destructive buttons is still open. Gate them in the UI before
  claiming role-based UX.

## Alternatives considered

- **In-memory token only.** Survives XSS better, and is what the notification dashboard
  chose. Rejected here because a refresh during inspection would force another login, and
  a refresh endpoint does not exist on the backend.
- **`localStorage`.** Survives closing the tab, which lengthens the exposure. Rejected.
- **Cookie session.** Would need backend changes. The API is a stateless JWT bearer
  (backend ADR 0005).
