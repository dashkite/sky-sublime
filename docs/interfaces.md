# Sky Sublime Interfaces

This document defines the architectural boundaries for `@dashkite/sky-sublime`.
For complete signatures and usage details, read [Reference](reference.md) and [README](../README.md).

## Public Interface

The public interface contains the Sky rulebase bundle, individual request and response rulebases, and the `Locator` class exported to external consumers via `@dashkite/sky-sublime` and its declared subpaths.
Callers and remote Sky discovery endpoints at this boundary are untrusted.
Public entry points and Athena rulebases MUST validate colloquial builder inputs alongside discovered API descriptions, failing fast by throwing or recording an `Error` on disallowed HTTP methods, unsupported media types, or missing and mismatched authorization credentials.

- **Root Rulebase Bundle (`@dashkite/sky-sublime`)**:
  - Default export `{ request, response }`: Composite Sky rulebase plugin passed to `Sublime.make([ sky ])` to extend [`Request.Builder`](reference.md#requestbuilder) and [`Response.Builder`](reference.md#responsebuilder) with Sky API discovery, logical resource URL encoding, media-type negotiation, and authorization verification.
- **Standalone Rulebase Subpaths (`@dashkite/sky-sublime/request`, `@dashkite/sky-sublime/response`)**:
  - `request` (`@dashkite/sky-sublime/request`): Athena request rulebase backed by `@dashkite/sublime/state` (`State`) and `@dashkite/scout` that discovers origin API metadata (`Scout.discover`), encodes logical `{ origin, name, bindings }` resources (`Scout.encode`), assigns default `content-type`, `accept`, and authorization challenge specifiers, and rejects invalid methods, media types, or credentials via `state.throw`.
  - `response` (`@dashkite/sky-sublime/response`): Athena response rulebase backed by `State` and `@dashkite/scout` that resolves the originating request resource's API description and assigns the response `content-type` header when body content is present.
- **Resource Locator Subpath (`@dashkite/sky-sublime/locator`)**:
  - [`Locator`](reference.md#locator) (`@dashkite/sky-sublime/locator`): Subclass of `@dashkite/sublime/xurl` (`XURL`) providing [`Locator.decode`](reference.md#decode) to discover an origin's Sky API description and destructure a target URL into a logical resource `{ name, bindings }` handle alongside inherited `domain`, `target`, and `query` getters.
- **Sublime and Scout Protocol Boundary**:
  - Because `request` and `response` execute as extension rulebases inside `@dashkite/sublime` builders and consume external discovery metadata from `@dashkite/scout`, discovered API descriptors and caller-supplied `resource` or `authorization` records are treated as untrusted inputs validated against `Scout.method`, `Scout.types`, and `Scout.authorization` contracts before mutating canonical builder output.

## Internal Interfaces

Internal interfaces represent the module composition boundary inside `src/`.
Callers at these boundaries are trusted.
Internal rule callbacks operate on `State` instances managed by the Athena evaluation loop and MUST NOT duplicate `State` lifecycle guards.

- **Rulebase Composition (`src/index.coffee`, `src/request/index.coffee`, `src/response/index.coffee`)**:
  - `request` (`src/request/index.coffee`) and `response` (`src/response/index.coffee`): Assembled by `src/index.coffee` into the `{ request, response }` plugin descriptor expected by `Sublime.make`, sharing `State.make`, `state.clone()`, and `state.equal()` equilibrium hooks during Athena evaluation.

## Boundary Evolution

Boundaries are fluid during active development.
Authors MAY adjust boundaries between internal and public categories provided they update the Contract Triad in lockstep:
1. Update Code: Add boundary precondition validation (or rulebase contract checks) when promoting an internal symbol to public, or remove redundant defensive guards when demoting a public symbol to internal.
2. Update Tests: Add or update boundary rejection tests and postcondition assertions in the corresponding test module.
3. Update Documentation: Update both `docs/interfaces.md` and `docs/reference.md`.
