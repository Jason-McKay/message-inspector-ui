# 7. Bootstrap compiled from source, with Angular Material removed

- **Status:** Accepted
- **Date decided:** 2026-08-27
- **Date recorded:** 2026-12-24

## Context

The UI started with Angular Material. The confirmation modal, tables and navbar later
moved to Bootstrap markup, and the Material theme was unused. Prebuilt Bootstrap CSS
cannot take the app's colour tokens: those have to override Bootstrap's `!default`
variables **before** Bootstrap uses them.

## Decision

- Angular Material is gone, dependency included. All UI is Bootstrap markup.
- Bootstrap 5 is **compiled from source** in `src/styles.scss`, not pulled in as prebuilt
  CSS through `angular.json`.
- The import order is load-bearing: `bootstrap/scss/functions`, then
  `src/styles/_tokens.scss`, then `bootstrap/scss/bootstrap`. ngx-toastr's
  `toastr-bs5-alert` variant comes after Bootstrap, so toasts derive from the same
  `$success` / `$danger` tokens.
- The bare `bootstrap/...` paths resolve through `stylePreprocessorOptions.includePaths`
  in `angular.json`, set on the **build and test builders both**. The same block carries
  `sass.silenceDeprecations: ["import"]` on both: Bootstrap 5.3 is consumed through
  `@import`, which Dart Sass deprecates, and it has no `@use` API to migrate to.

## Consequences

- Changing a token in `_tokens.scss` recolours Bootstrap and the toasts together.
- Forgetting `includePaths` or the Sass silence on the test builder makes the suite fail
  to compile while the app still builds.
- Per-component SCSS sits on top of the compiled Bootstrap.

## Alternatives considered

- **Keep Angular Material.** Rejected: the templates had already moved to Bootstrap, and
  the Material theme was unused.
- **Prebuilt Bootstrap CSS plus a second stylesheet.** Rejected: token overrides have to
  land before Bootstrap's `!default` variables are used, which prebuilt CSS has already
  done.
