# @vskstudio/takt-react

## 0.10.3

### Patch Changes

- Package metadata now names VSK, the company that publishes Takt, as author and copyright holder (previously "VSK Studio"). No code change.

## 0.10.2

### Patch Changes

- c576542: Depends on takt-core 0.12.3, which stops the takt.auto.js bundle from overwriting window.takt.

## 0.10.1

### Patch Changes

- b8880f6: Embarque takt-core 0.12.2 : liste unique de 21 extensions de téléchargement.

## 0.10.0

### Minor Changes

- 704c544: Requires `@vskstudio/takt-core` >=0.12.1. New `redactUndecodablePaths` prop on `<Takt>` and `redact-undecodable-paths` attribute on `<takt-analytics>` (`false` or `0` decodes undecodable paths leniently instead of masking them). New `track-404` presence attribute and `file-extensions` attribute on `<takt-analytics>`, matching the `track404` prop and the `files` extensions. `normalizeHost`, `TrackOptions` and `RouteTemplateResolver` are re-exported from core.

## 0.9.1

### Patch Changes

- Published to npm through Trusted Publishing (OIDC) instead of a long-lived token. No runtime change.

## 0.9.0

### Minor Changes

- Requires `@vskstudio/takt-core` 0.11.0 or later, and the self-contained `/element` build now bundles it: route redaction applies to outbound-link and file-download destinations and to the `404` path, `exclude` matches case-insensitively on the percent-decoded path, and the server client refuses a plain `http://` endpoint outside localhost.

## 0.8.0

### Minor Changes

- d346934: New `redactRoutes`, `routeTemplates` and `routeTemplate` props on `<Takt>`, forwarded to core, and a `redact-routes` attribute on `<takt-analytics>`. `routeTemplate` is always read from the latest render. The new `reactRouterTemplate(router)` helper resolves the matched route template of a React Router data router (`createBrowserRouter`) without depending on `react-router`. Requires `@vskstudio/takt-core` 0.10.0.

## 0.7.0

### Minor Changes

- 2be6e6b: New `debug` prop on `<Takt>` and `debug` attribute on `<takt-analytics>`. `useTakt().optOut()`, `optIn()` and the new `isOptedOut()` work before `<Takt>` mounts, and the package re-exports `optOut`, `optIn` and `isOptedOut` from core. Requires `@vskstudio/takt-core` 0.9.0, where `scrubUrl` also covers outbound-link and file-download URLs.

## 0.6.2

### Patch Changes

- Realign the README and the JSDoc of the `tagged`, `trackQuery` and `queryParams` props with the package code. The autocapture selector is `[data-takt-event]`, the default ingest endpoint is the hosted Takt collect URL, and the query-string policy follows trackQuery > queryParams > strip. No runtime change.

## 0.5.1

### Patch Changes

- Require takt-core >=0.6.0, whose default ingest endpoint and stats/widget host are now the hosted Takt origin (https://taktlytics.com). Docs updated to match; no wrapper code change.

## 0.5.0

### Minor Changes

- 3240324: Expose advanced tracker options: enabled, sampleRate, trackQuery, queryParams,
  scrubUrl (function prop / config only) and tagged. Peer dep raised to takt-core >=0.5.0.

## 0.3.1

### Patch Changes

- Harden widgets: render `src` after `{...rest}` so a consumer-passed `src` can no longer override the built URL, and add a default `referrerPolicy="strict-origin-when-cross-origin"` to `<TaktEmbed>` (overridable). Document that `host` must be an absolute http(s) URL.

## 0.3.0

### Minor Changes

- Add native `TaktBadge` and `TaktEmbed` widget components and re-export the public stats client (`createStats`) and widget URL builders from `@vskstudio/takt-core`. Requires `@vskstudio/takt-core` >= 0.3.0.

## 0.2.0

### Minor Changes

- Align with `@vskstudio/takt-core` 0.2 (peer dependency bumped to `>=0.2.0`):
  custom event `props` and `revenue` now flow through `useTakt()`, `useTaktEvent()`
  and `<TaktEvent>`.
  - Ref-forwarding `<TaktEvent>` and StrictMode-correct `<Takt>` boot.
  - Fully typed no-op fallback and structural `TaktInstance` declaration emit.
  - SSR import safety hardened (lazy element class for Node).

## 0.1.0

### Minor Changes

- Initial release: idiomatic React wrapper for Takt analytics.

  - `<Takt>` provider component (SSR-safe boot in `useEffect`, `'use client'`)
  - `useTakt()` hook with a never-throwing no-op fallback
  - `useTaktEvent()` hook and `<TaktEvent>` component for declarative click tracking
  - React-free `<takt-analytics>` custom element via `./element`
