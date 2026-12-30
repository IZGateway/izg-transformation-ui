# CLAUDE.md

This is the single instruction file for AI coding agents (Claude Code and GitHub Copilot) in this repository. `.github/copilot-instructions.md` is an exact copy, kept for Copilot clients that do not read `CLAUDE.md`. Edit only the root `CLAUDE.md` (never the copy), then run `cp CLAUDE.md .github/copilot-instructions.md`. A CI check fails the pull request if the two differ.

Xform Console (package `izg-transformation-console`) is a Next.js UI for managing the pipelines, solutions, and mappings used by the IZ Gateway Transformation Service (`izgw-transform`). It runs on AWS ECS (Fargate) in a Docker image built on `ghcr.io/izgateway/alpine-node-openssl-fips`. nginx comes from that base image and terminates TLS on 443, then proxies to Next.js on port 3000.

Stack: Next.js 16 (**Pages Router**), React 18.3, TypeScript 5.9 (`strict: false`), MUI v5 + `@mui/x-data-grid` v6 + Emotion, next-auth 4 with the Okta provider, SWR + axios, `@dnd-kit` (solution reordering), markdown-it (in-app help), Winston with the ECS format. Tests: Jest 30 + Testing Library (jsdom) and Playwright 1.65. Lint: ESLint 9 flat config (`eslint.config.mjs`) + Prettier 2. Node 24.x (CI and the base image).

## Rules

- **Public repo.** Never put secrets, tokens, credentials, certificates or keys, AWS account or resource IDs, internal hostnames or URLs, people's names, or PHI in code, tests, fixtures, commits, PR descriptions, or docs. Use placeholders such as `example.com`. Test data must be synthetic.
- **Definition of done:** run `npm run build` and `npm run code-quality-check`, plus the Jest tests for what you changed, and report the results. Lint and type-check alone do not catch build-time route problems.
- **Pages Router only.** Everything lives in `src/pages/`. No `app/` directory, server components, or `'use client'`.
- **The browser never calls the backend.** Add a Next.js API route in `src/pages/api/` that proxies through the `serverside/` helpers (see Architecture).
- **Never put tests or helper modules under `src/pages/`.** With no `pageExtensions` set, every `.ts`/`.tsx` file there is built as a route.
- **Env files:** copy `.env.example` to `.env` (and `.env.test.example` to `.env.test` for e2e). Never edit the `.example` files with real values. `.env` and `.env.test` are git-ignored; keep it that way.
- **Dependencies:** ask before adding or changing one. CVE and override updates come from the `security-updates.yml` automation (`@izgateway/dependency-scripts`); don't write custom update scripts. `package-lock.json` is tracked even though `.gitignore` lists it, and CI uses `npm ci`, so commit lockfile changes along with `package.json`.
- **Git:** branch off `develop`, named after the Jira ticket (e.g. `IGDD-1234`). Commit messages must be Conventional Commits (`feat:`, `fix(ci):`, `chore(deps):`). A husky `commit-msg` hook runs commitlint. Commit only when asked, and never push to `develop`. Releases run only through the Release - Standard / Release - Hotfix workflows.
- **OpenSpec:** before you change behavior that a spec in `openspec/specs/` covers, read the spec and keep the code consistent with it.
- **Styling:** use the theme palette (`src/styles/theme/palette.ts`). Don't hardcode colors.

## Commands

```bash
npm install                     # needs a GitHub Packages token for @izgateway/* (see below). README uses --force
npm run dev -- --port 80        # next dev. The local Okta client redirects to http://localhost (port 80)
npm run build                   # next build
npm run start                   # next start (production server on 3000)
npm run lint                    # eslint .
npm run lint:fix                # eslint src --fix
npm run type-check              # tsc --noEmit (covers e2e/ too)
npm run code-quality-check      # lint + type-check. This is the CI gate
npm test                        # jest. Collects e2e specs too, see below
npx jest src/lib/rbac.test.ts   # single test file
npx jest src/lib/rbac.test.ts -t "allows unknown routes by default"   # tests whose name matches, in one file
npm run test:e2e                # Playwright: Chrome + Firefox + WebKit, headless
npm run test:e2e:chrome         # Chrome only (test:e2e:dev = Chrome headed)
npx playwright test e2e/tests/solutions.spec.ts --project=Chrome   # single e2e spec
npm run test:e2e:report         # open the last HTML report
npm run capture-screenshots     # headed, manual Okta login; refreshes public/help/images/
npm run validate-help-panel     # checks that every HelpButton opens non-empty help (needs XFORM_BASE_URL/USERNAME/PASSWORD)
npm run start:local-dev         # local-docker/ nginx container on 443 + npm run dev
npm run start:local-docker      # full image via root docker-compose.yml (needs .env and SSL_SOURCE)
```

- **`@izgateway/*` packages** come from GitHub Packages (`.npmrc` scopes `@izgateway` to that registry). That includes `uuid`, which is aliased and overridden to `@izgateway/uuid-cjs`. Without a registry token the install fails. Stop and tell the user.
- **`npm test` picks up the Playwright specs.** `jest.config.js` (via `next/jest`) does not exclude `e2e/`, so a bare run also collects `e2e/tests/*.spec.ts`. They fail under Jest. Pass paths (e.g. `npx jest src`) to run unit tests only.
- **Broken scripts:** `xform:compose:up|down|logs` point to `docker-compose.local.yml`, and `swagger:generate-doc` points to `src/next-swagger-doc.json`. Neither file exists.
- **E2E runs against a deployed console**, the dev environment by default. `BASE_URL`, `OKTA_USERNAME` and `OKTA_PASSWORD` come from `.env.test`, which `playwright.env.setup.ts` loads. The `setup` project (`e2e/auth.setup.ts`) logs in to Okta once and saves `e2e/.auth/user.json` for the browser projects. The suite is read-only: it opens forms and the reorder UI but never submits. `capture-screenshots.spec.ts` is excluded from the browser projects. Playwright browsers: `npx playwright install --with-deps && npx playwright install chrome`.

## Architecture

**Routing.** Pages: `/manage` (pipelines), `/solutions`, `/mapping`, `/add/<pipeline|solution|mapping>`, `/edit/<pipeline|solution|mapping>/[id]`, `/user`. `/` permanently redirects to `/manage` (`next.config.js`). Navigation is the collapsible drawer in `src/components/Navigation/`.

**Auth and RBAC.** next-auth 4 with Okta (`src/pages/api/auth/[...nextauth].ts`). Sessions are JWTs that last 30 minutes. The jwt callback merges group claims from the profile, the ID and access tokens, and Okta userinfo. Then `getRolesFromGroups` (`src/lib/rbac.ts`) maps the groups to `XformRole`s, after normalizing case and punctuation:
- The roles are `pipeline-*`, `solution-*` and `organization-*` (`-reader`, `-writer`, `-deleter`), plus `admin` and `xform-sender`. `xform-sender` alone cannot open the console. Mappings are gated by the `organization-*` roles.
- `src/middleware.ts` (next-auth `withAuth`) redirects a page request to `/api/auth/error?error=AccessDenied` when `canAccessConsole` or `canAccessPath` fails. Path rules are in `ROUTE_ROLE_RULES`. **Every new page needs an entry there**; unmatched paths are allowed by default. For `/api/*` the middleware only requires a token. `/api/auth`, `/api/healthcheck` and `/api/deephealthcheck` are open.
- Components hide actions with `hasAnyRole` and the exported `*_READ_ROLES` / `*_WRITE_ROLES`.
- `session.user.isAdmin` is just `roles.includes('admin')`. Its only server-side use is `/api/deephealthcheck`, which returns dependency detail only to admins. `src/components/AdminGuard.tsx` exists, but nothing imports it.
- Logout calls next-auth `signOut()` and then the Okta sign-out URL.
- `CONFIGURATION.md` says `OKTA_SCOPE` must include `groups` for RBAC. The code default (`openid email profile`) does not include it.

**API proxy to izgw-transform.** API routes call `src/pages/api/serverside/FetchDataFromEndpoint.tsx` or `PushDataToEndpoint.tsx` against `${XFORM_SERVICE_ENDPOINT}/api/v1/...` (pipelines, solutions, mappings, organizations, `preconditions/{available,fields}`, `operations/{available,fields}`). They forward the user's Okta access token as a Bearer token, taken from the JWT or, failing that, from the in-process `tokenStore` (`src/lib/tokenStore.ts`). They also present the mTLS client cert and key (`XFORM_SERVICE_ENDPOINT_CRT_PATH`, `_KEY_PATH`, `_PASSCODE`). `XFORM_SERVICE_ENDPOINT_USE_CERT=false` turns off the cert and `XFORM_SERVICE_ENDPOINT_USE_JWT=false` turns off the token. API routes do not check roles; the backend makes the authorization decision.

**Error redaction.** Every backend error goes through `redactHttpError` (`src/utility/sanitizeHttpError.ts`) before it is logged or rethrown, because the raw AxiosError carries the bearer token and key material. Keep this for any new proxy call. Connection failures become `ServiceUnavailableError` (`src/utility/serviceUnavailable.ts`), which renders `ServiceUnavailablePage`.

**API middleware and audit logging.** Every route exports `withMiddleware('logRequest')(handler)` or `withMiddleware()(handler)` from `src/pages/api/api-middleware-helper.ts` (`next-api-middleware`). It wraps the chain in an AsyncLocalStorage context (`src/lib/Context.ts`, `src/lib/requestContext.ts`) that carries the session, so log lines get user attribution. `LOG_LEVEL=debug` logs full requests and responses, which is sensitive. `logger.ts` (root) redirects `console.*` to Winston in ECS JSON format. In production it also writes `logs/log.json`, which filebeat ships to Elasticsearch when `ELASTIC_API_KEY` is set (`run_and_monitor.sh`).

**In-app help.** `<HelpButton docPath="pipelines/create-edit">` opens `HelpPanel`, which fetches `/help/<docPath>.md` from `public/help/` at runtime and renders it with markdown-it (`html: false`). Relative links and images are rewritten to `/help/...`. `public/help/` is the user guide; `public/help/contributing.md` explains how to edit it. `doc/` holds notes on the documentation process.

**Runtime config.** `NEXT_PUBLIC_OKTA_ISSUER` and `NEXT_PUBLIC_GA_ID` are baked in at build time as `BAKED_*` placeholders. At container start, `replace-variable.sh` swaps them in the built JS for the runtime values. Other `NEXT_PUBLIC_*` vars are not swapped. Besides the backend and Elastic vars above, the app needs `OKTA_CLIENT_ID` / `OKTA_CLIENT_SECRET`, `OKTA_ISSUER_PATH` / `OKTA_USERINFO_PATH`, and `NEXTAUTH_URL` / `NEXTAUTH_SECRET`. Full list: `CONFIGURATION.md`.

**Data model.** An Organization (`id`, `organizationName`) owns Pipelines (`pipelineName`, `description`, `organizationId`, an ordered list of solutions) and Mappings (these have a `notes` field). A Solution is a reusable transformation step (`id`, `solutionName`, `version`, `description`, `active`). Preconditions and operations are looked up from the backend's `available` and `fields` endpoints.

**Components and state.** One directory per component under `src/components/<Name>/` with an `index.tsx` and sub-files. List and add pages wrap their content in `<Container title="...">`, `<AppHeaderBar>`, `<ErrorBoundary>` and `<Footer>` (see `src/pages/manage/index.tsx`). Wrap data-dependent sections in `<ErrorBoundary>`. Global state is React Context: `AppProvider` / `CombinedContext` in `src/contexts/app.tsx`. There is no state library. Put `data-testid` on interactive elements. Use named exports in `src/lib/` and `src/utility/`.

## CI / deploy

| Workflow | Trigger | What it does |
|---|---|---|
| `deploy.yml` | Push or PR to `develop`, weekdays 10:00 UTC, manual | `npm ci`, then `code-quality-check`. The Jest step is commented out. Builds the image and force-deploys the dev ECS service, on PRs too. On a run started by Dependabot (`github.actor == 'dependabot[bot]'`), only the install and `code-quality-check` run; tag, image push and deploy are skipped (see `.github/WORKFLOW_TRIGGERS.md`) |
| `release.yml` / `hotfix.yml` | Manual | Call `_release_common.yml`: `code-quality-check`, `npm test` (`continue-on-error`), `npm audit --audit-level=high` (hard gate), then build and push the image and create the GitHub Release. Has `dry-run` |
| `scan-ecr-image.yml` | Called by the release, or manual | Advisory Inspector2 scan report. Never fails the release |
| `playwright-nightly.yml` | Weekdays 07:00 UTC, manual | Full e2e suite against dev. Adds the runner address to the CI runner security groups of the dev console load balancer for the run (group IDs from the repository secrets `AWS_SECURITY_GROUP_ID_US_EAST_1` and `AWS_SECURITY_GROUP_ID_US_WEST_2`; an empty secret adds no rule). Uploads the HTML report and reports failures to Jira |
| `security-updates.yml` | Daily 03:15 UTC, manual | `@izgateway/dependency-scripts` updates overrides and fixes CVEs. Gates its auto-PR on `code-quality-check` and `build`; test and audit are `continue-on-error` |
| `create-release-branch.yml` / `create-image.yml` | Manual | Create a release branch and build/push its image / generate a release timestamp |
| `gitleaks.yml` | Manual only | Secret scan |

Workflows ignore changes to other workflow files through negated `paths-ignore` patterns (see `.github/WORKFLOW_TRIGGERS.md`). The Dockerfile passes the GitHub Packages token as a BuildKit secret (`--secret id=npm_token,env=NPM_TOKEN`). Never pass it as a build arg or on the npm command line.

## Testing notes

- Unit tests go in a `tests/` folder beside the component (`src/components/<Name>/tests/`), or next to the module as `*.test.ts` in `src/lib/` and `src/utility/`. The tests already under `src/pages/api/**` are built as routes (see Rules), so don't add more there.
- Jest uses `next/jest` with `jest-environment-jsdom` and `jest.setup.js`. The setup file loads jest-dom and polyfills `setImmediate`, which Winston needs under jsdom.
- jsdom is overridden to `^28.1.0`, which pulls `html-encoding-sniffer@6` → ESM-only `@exodus/bytes`. This was reported to break every jsdom suite with `ERR_REQUIRE_ESM`. On Node 24 the jsdom suites run, because Node 24 can `require()` ESM. If you see that error, check your Node version first.
- CI never hard-gates on Jest (see the table), so a green pipeline does not mean the tests pass. Run them yourself.

## Dependency notes

- Goal: no `npm warn deprecated` on a fresh install. Root `overrides` pin transitive packages, including `glob` (`14.0.9`), `minimatch`, `jsdom`, `test-exclude`, and `uuid` → `@izgateway/uuid-cjs`. The automation rewrites them, so check `package.json` for the current values instead of trusting a note.
- Removed as unused: `react-axe` and `ts-node-dev` (`@axe-core/react` is the a11y checker, dev only, in `src/pages/_app.tsx`), and `@mui/lab`, `@mui/x-date-pickers` and `react-to-print`. Every published `@mui/base` version is deprecated, so don't add a package that depends on it. Don't start a React or MUI major upgrade as part of another change.
- commitlint v21 and later need Node 22.12 or newer; check `package.json` before bumping it.
- Several declared runtime deps are not imported anywhere in `src/` (e.g. `saml2-js`, `xml-crypto`, `xml2js`, `swagger-ui-react`, `next-swagger-doc`). Don't build on them, and ask before removing them.

## OpenSpec

- Config: `openspec/config.yaml` (`schema: spec-driven`). Capability specs live in `openspec/specs/<capability>/spec.md`. In-flight changes live in `openspec/changes/<name>/` (proposal, design, specs, tasks), and finished ones move to `openspec/changes/archive/`. To see what is active, list `openspec/changes/`. This file does not track it.
- Use the `/opsx:*` commands (`.claude/commands/opsx/`, `.github/prompts/`) and the `openspec-*` skills (`.claude/skills/`, `.github/skills/`) only when asked. While implementing a change, read its `proposal.md` and `design.md` first, and tick items off in `tasks.md` as you go.

## Other docs

`README.md` (local setup, e2e setup), `CONFIGURATION.md` (env vars), `RELEASE_NOTES.md` (version history), `.github/WORKFLOW_SCHEDULE.md`, `.github/WORKFLOW_TRIGGERS.md`, `.github/NPM_DEPENDENCY_STRATEGY.md`.
