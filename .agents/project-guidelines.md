# fetch-client-kit project guidelines

Framework-agnostic browser fetch client: on a `401` it refreshes auth once and retries, deduplicating concurrent refreshes. How auth attaches (cookie, bearer, CSRF) is the one pluggable seam, an `AuthStrategy`. Optional `/upload` subpath for uploads with progress and cancellation. Zero runtime dependencies.

## Commands and gates

Run everything through `lane run --repo fetch-client-kit --lane default -- <cmd>` (`~/proj/CLAUDE.md`, *Tests and lanes*); the pre-push hook below runs bare, as the fast kit packages do.

| Command | What it does |
|---|---|
| `npm ci` | install from the lockfile |
| `npm run hooks` | once per clone: `git config core.hooksPath .githooks` |
| `npm run typecheck` | `tsc --noEmit -p tsconfig.typecheck.json` |
| `npm test` | `vitest run` (one file: `npx vitest run src/__tests__/<name>.test.ts`) |
| `npm run compile` | `tsc` into the committed `dist/` |
| `npm run verify:dist-fresh` | fails when `dist/` is stale against `src/` |
| `npm run verify:pack` | packs the tarball, installs it in a throwaway project, checks CJS and ESM named exports |
| `npm run verify:separation` | reads the built `dist/` and fails if the core module references upload code (run after `compile`) |
| `npm run verify` | `typecheck`, `test`, `compile`, `verify:separation`, `verify:pack`, `verify:dist-fresh` in that order; the gate before calling work done |

`.githooks/pre-push` runs `npm install --prefer-offline` (fails if the lockfile changes), `deploy-kit verify-pins`, then `npm run verify`. `git push --no-verify` is the only bypass; use it for a WIP or docs-only branch, never to get past a red check.

Release: a change touching `src/` ships a fragment (`npm run release:note -- --kind <kind> --slug <slug> --summary "..."`; `npm run release:hygiene -- --base origin/main` checks it); `npm run release:cut` bumps the version and `CHANGELOG.md`. Steps in `RELEASING.md`.

## Architecture rules

- One single-flight refresh per client: concurrent `401`s await the same promise, and `onAuthFailure` fires once per refresh attempt. Auth-endpoint paths (`authPathPrefixes`) never trigger a refresh.
- `exchange` is the one `401` -> refresh -> resend loop; `request` and `upload` are both built on it, never a second loop.
- `src/index.ts` and `src/cancellation.ts` must not reference upload code (`XMLHttpRequest`, `xhrUploadTransport`, a require of `./upload`); `npm run verify:separation` reads the built `dist/` and fails otherwise.
- The default `fetcher` is late-bound (`(input, init) => fetch(input, init)`), so a test stub installed after client construction is honoured.
- An `AuthStrategy.refresh` never throws: failure is `false`. `onAuthFailure` is an observer; its throw never replaces the request's own error.
- Self-typed bodies (`FormData`, `Blob`, typed arrays, `URLSearchParams`, `ReadableStream`) get no default `Content-Type`; only text bodies default to JSON.
- Cross-tab refresh coordination is a nicety for `bearerAuth` only, not a security control; the server-side grace window is the authoritative protection.

## Conventions

- TypeScript, `src/` compiled to `dist/` with `tsc`; `dist/` is committed and `verify:dist-fresh` enforces it, so run `npm run compile` after any `src/` edit.
- Tests: `src/__tests__/*.test.ts` (vitest).
- Every export is a compatibility commitment: add it to `src/index.ts`, and to the README `## API` in the same change.

## Pointers

- Public API, defaults and errors: `README.md` `## API` (source: `src/index.ts`).
- `CONTRIBUTING.md`, `RELEASING.md`, `.changes/README.md`: contribution and release mechanics.
- Fleet boundaries and catalog entry: `packages-meta`; code standards: `agent_brain/knowledge/shared-package-standards.md`.
- Personal workflow standards load from `~/proj/CLAUDE.md`; this file does not restate them.
