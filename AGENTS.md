# Kanby Web — Agent Instructions

The React web client for Kanby, a kanban app. Each user has their own private boards, cards and labels. This SPA talks to the Kanby Spring Boot backend (`~/IdeaProjects/kanby`) over a versioned REST API under `/api/v1`, described by an OpenAPI contract. A native mobile app uses the same backend and the same Figma designs. It lives in a different repo.

`CLAUDE.md` is a symlink to this file. Edit `AGENTS.md` only.

The `react-*` skills in `.claude/skills/` hold the detailed conventions and code patterns. They were written for another project, so some of their examples (paths, token names, fonts, breakpoints) don't apply here. This file holds the project-level architecture, the decisions that are already made, and every place where Kanby deviates from the skills (listed in §13). **When this file and a skill disagree, this file wins.** Mention the conflict when you hit it, so the skill can be fixed.

---

## 1. Working Rules: Decisions Belong to the User

- **Never make a product or design decision the user hasn't made.** That covers screens, states, layout, copy, validation rules and limits, what happens after an action, error behavior users see, and which feature a capability belongs to. Figma and the API spec answer these. If they don't, ask.
- **Never fill a gap with an assumption.** If a requirement is ambiguous, stop and ask one precise question. Don't implement a guess and mention it afterwards.
- **Disagree openly, but never decide.** If an alternative to something the user decided looks better, propose it: what you would change, why, and the trade-offs. Then wait for the user's decision. Until they choose, keep building their version or pause. Never implement your alternative in the meantime.
- **You may decide** purely technical details that the skills and this file fully determine: names that follow the naming tables, file placement, test structure, internal helpers.
- **Raise conflicts.** If code, this file, a skill, Figma and the API spec disagree, point it out and ask which side is right. Don't silently "fix" either side.
- **Ask before adding** a dependency, a third-party service or script, a new feature folder, or a new `core` folder.
- **Open decisions** (§12) are not yours to settle. When work reaches one, ask.
- When the user makes a new project-wide decision, propose adding it to this file.
- Three choices exist **to limit complexity at the current size**, not because the alternatives are wrong: one user per account with private data, last write wins instead of conflict handling, and no live updates (no WebSocket, SSE or polling beyond TanStack Query's refetching). Don't reintroduce those alternatives unprompted. If requirements change, say so and propose a re-evaluation.

---

## 2. Tech Stack

| Concern | Choice |
|---|---|
| App type | Client-side SPA. No SSR, no React Server Components, no Next.js. |
| Build / runtime | Vite, TypeScript (strict), npm. Node 26 LTS, pinned in `.nvmrc` and `engines`. |
| UI | React 19 with the React Compiler |
| Routing | TanStack Router, file-based, in `src/app/routes` |
| Server state | TanStack Query v5 |
| API contract | Zod schemas and TS types **generated** from the backend's OpenAPI spec (§6). Generator not chosen yet. |
| Forms | React Hook Form + Zod |
| Styling | Tailwind CSS v4 with tokens from Figma. Design system components in `core/ui`, built from shadcn/ui on Radix primitives and restyled to Figma. |
| Icons | SVGs exported from Figma, one React component per icon in `core/ui/icons` |
| Fonts | IBM Plex Sans and IBM Plex Mono, self-hosted |
| Drag & drop | dnd-kit, with its keyboard sensor and screen reader announcements |
| i18n | react-i18next, English only |
| Lint / format | oxlint (with import boundaries), Prettier |
| Tests | Vitest, React Testing Library, user-event, MSW, Playwright |

**Current state:** the repo is the Vite scaffold (`App.tsx` with a default export, no router, no Tailwind, no tests, no Prettier). Build the layout from `react-project-structure` before building features. Add each dependency in the change that first needs it.

---

## 3. Architecture

The full rules are in `react-project-structure`. In short:

```
api/
  openapi.yaml      committed copy of the backend's OpenAPI spec (§6)
src/
  main.tsx
  app/              router, route files, providers, app shell. The only place that knows every feature.
  core/
    api/            HTTP client, DataError, QueryClient, generated API code (generated/)
    auth/           session, fetchWithAuth, refresh, auth calls
    ui/             design system: components, icons, theme tokens
    i18n/           i18next setup, shared translations
    utils/
  features/<feature>/
    api/  components/  hooks/  utils/  types.ts
```

- Features never import each other. Shared code moves to `core` when a second feature needs it.
- Import boundaries are oxlint rules, and a test checks that the rules still catch violations. **Never weaken or delete a boundary rule to make a gate pass.** If a rule seems wrong, ask.
- Root/Screen split with view-model hooks, as in `react-presentation-mvi`.
- Server data lives only in the TanStack Query cache. Shareable and reload-relevant state lives in the URL.

### Features

| Feature | Covers | Figma page |
|---|---|---|
| `auth` | register (live password rules), sign in, session expired, account menu and log out | Login & register `5:3`, "Log out" section on Import & export `5:5` |
| `boards` | board list, new/rename/delete board, board view, columns (add, rename, delete), quick-create card, search & filter, drag & drop | Board list `5:4`, Board view `5:6` |
| `cards` | card details (side panel, full screen on phone, detail pane in phone landscape), editing, labels on a card, move to another column (phone), delete, unsaved changes | Card details `5:7` |
| `labels` | labels page, new/edit/delete label | Labels `5:8` |
| `transfer` | export a board, import a board (new board vs. replacing one) | Import & export `5:5` |

Don't create another feature folder without asking.

---

## 4. Figma: The Single Source of Truth for UI

**Figma is the only source for how the UI looks and behaves.** Layout, spacing, colors, type, components, states, copy and responsive behavior all come from Figma. Never invent UI.

### When Figma can't be read

If a Figma MCP call fails (not authenticated, rate limited, node not found, timeout, empty result), **stop and tell the user that you couldn't fetch the design context: which call failed, for which node, and the error.** Then wait. Don't build the UI from memory, from another screen, from shadcn defaults, or from a guess at what it probably looks like. Don't build a "temporary" version to replace later.

### When something isn't designed

If a screen, state or component you need isn't in Figma, **stop and ask.** List the missing states. Build them only once a design exists or the user tells you which existing pattern to reuse. The same applies when Figma conflicts with the API contract or with this file: ask, don't pick.

### Where to find things

File: [Kanby](https://www.figma.com/design/rH2NWKZerc3RZZnhL4aAS7/Kanby) · file key `rH2NWKZerc3RZZnhL4aAS7`

**Start at the Cover page.** It is the index of the file and lists every page. Tokens and components are on the Design system page. **Each feature has its own page**: open the one for the feature you're working on to find its designs.

| Page | Node | What's there |
|---|---|---|
| Cover | `0:1` | Index: title, status, page list |
| Design system | `5:2` | **Foundations** section `41:1525` (color, type, spacing, radius, breakpoints, Scale), Brand, Icons, and all components: Actions, Inputs, Labels, Board, Data display, Feedback, Overlays, Navigation, Boards, Card details, Labels page |
| Login & register | `5:3` | Every size, live password rules, errors and other states (field errors, email already registered, wrong credentials, signing in, session expired) |
| Board list | `5:4` | Every size, scrolling on the phone, empty/loading/error, create/rename/export/delete |
| Import & export | `5:5` | Export, import (choosing a file, new board vs. replacing one), log out |
| Board view | `5:6` | Every size, new board/empty/loading/error, search & filter, quick-create a card, drag and drop, columns add/rename/delete |
| Card details | `5:7` | Every size, editing (validation, saving, label picker, move to another column), delete and leave (unsaved changes) |
| Labels | `5:8` | Every size, create/edit/delete, empty/loading/error |
| _Reference | `5:9` | A capture of an earlier HTML draft. **Reference only, not a spec.** |

Page node IDs are stable. Frame IDs inside pages change as designs change, so look them up with `get_metadata` on the page instead of copying them into code or docs. The "Review · step 1 check-in" frame on the Design system page is not a spec either.

### How to read the file

- Each screen page groups frames into **sections by flow**. Frames are named **`<feature>/<section>/<state>/<size>-<theme>`**, for example `auth/errors-and-other-states/session-expired/phone-dark`.
- Sizes: **desktop 1440**, **tablet portrait 768**, **phone 390**, **phone landscape 844** (a two-pane layout: column pane and detail pane). The web supports all of them. Compare every size of a screen before building it.
- Light and dark frames show the same screens with the Color collection switched.
- **Not web UI:** device chrome (status bar, home indicator, on-screen keyboard, system file picker) and parts marked **app only** (FAB, pull to refresh). They belong to the mobile app.
- Annotations on frames explain behavior. Follow them.
- Every screen is built from Design system instances. Implement the component in `core/ui` once and reuse it. Don't rebuild it per screen. Components local to a page (in a "Local components" section) still go through `core/ui` or the feature's `components/`.

### Workflow

1. Call `create_session` with the file key before the first Figma call of a task. It's a required Figma MCP step and changes nothing in the file.
2. `get_metadata` on the feature's page to find the frames for every state and size you need.
3. Load the `figma:figma-design-to-code` skill, then call `get_design_context` for each frame. Check the result with `get_screenshot`.
4. Use `get_variable_defs` for tokens.
5. Treat generated markup as a reference. Map it to `core/ui` components and token classes. Never paste raw hex values, pixel values or absolute positioning from it.
6. Copy text in the designs is the source for the English translation strings.

---

## 5. Design System (Deviations from `react-ui-components`)

The skill's process applies (shadcn/Radix as the base, `cn` + `cva`, prop conventions, previews). Its concrete values come from another project. For Kanby:

- **Tokens:** color, spacing, radius, type style and breakpoint names and values come from **Kanby's Foundations** via `get_variable_defs`. Name theme tokens after the Figma variables (`/` becomes `-`). The token tables in the skill are examples, so don't copy them.
- **Fonts:** IBM Plex Sans and IBM Plex Mono, self-hosted (for example with @fontsource). No Google Fonts or other font CDN.
- **Scale mode:** Figma's Scale collection has a **Standard** and a **Touch** mode (control heights, icon sizes). Touch applies under `@media (pointer: coarse)`, Standard otherwise. This is independent of the breakpoints. Both modes are defined in the theme.
- **Breakpoints:** read them from Foundations and define them once in the theme. Don't assume the skill's 640/1024.
- **Icons:** Figma's icons are Lucide-based, but we **export each icon from Figma as an SVG component**, as the skill says. Don't install `lucide-react`. Keep Figma's 1.6 px stroke, replace colors with `currentColor`, and render icons only through `Icon` and `IconButton`. Icon sizes follow the Scale tokens.
- **Theme:** light and dark always follow `prefers-color-scheme`. No in-app switch, no `dark:` variants.

---

## 6. Backend and API Contract

The backend generates its OpenAPI spec from code and commits it as a snapshot. Mobile clients generate type-safe code from it. This client does the same.

- **The backend repo is at `~/IdeaProjects/kanby`.** Use only this path for the backend, never another checkout or a guessed location. Read it when you need context (its `AGENTS.md`, controllers, DTOs, error codes), but **never change files there.**
- The backend commits its spec at `openapi/openapi.yaml`. A byte-identical copy is committed here at `api/openapi.yaml`. `npm run api:sync` copies it from the backend, so contract changes show up in this repo's diff, and CI doesn't need the backend repo.
- Zod schemas and TS types are **generated** from `api/openapi.yaml` into `src/core/api/generated/`. **Never edit generated files.** Regenerate with `npm run api:generate`. The spec change and the regenerated code go into one commit. **The generator isn't chosen yet:** propose one, with a sample of its output, and ask before adding it.
- Feature `api/` modules use the generated schemas and keep the rest of `react-data-layer`: plain API functions, hand-written mappers from DTOs to domain types, domain types in `types.ts`, `DataError` for failures.
- **Never invent an endpoint, field, enum value or error code.** If the spec doesn't have what a screen needs, stop and tell the user what's missing. The backend may not have built it yet.
- **Backend first, per feature.** Until a feature's endpoints are in the committed spec, build only what doesn't need them: tooling, the design system, the app shell, routing, auth plumbing.
- When MSW handlers are written before an endpoint is deployed, they follow the spec, not a guess.

What the contract guarantees (from the backend's `AGENTS.md`):

- Every route lives under `/api/v1/...`. A breaking change ships as a new version next to the old one.
- Errors come back as RFC 9457 ProblemDetail with a stable `SCREAMING_SNAKE_CASE` `code`. `dataErrorFromResponse` reads `code`, and features map known codes to messages. Each operation in the spec lists the codes it can return.
- IDs are UUID strings. Instants are ISO date-time strings in UTC, mapped to `Date` in the mappers.
- Nullability is the contract: a required property is non-null, an optional one may be missing or null.
- Enums are named schema enums. Polymorphic payloads are sealed hierarchies with an explicit discriminator, mapped to discriminated unions.

**Last write wins.** Update requests carry no version, and a later save overwrites an earlier one. There is no conflict UI. Data stays fresh through TanStack Query: refetch on window focus and invalidation after mutations. A `409` that still occurs gets the generic error handling.

---

## 7. Authentication

Follow `react-security`. Kanby specifics:

- **Scope is what Figma designs:** register (with live password rules), sign in, refresh, log out, and the "session expired" state. No password reset, email verification, change password or account settings. Don't build anything beyond that unless the user asks.
- **Access token:** short-lived JWT, **in memory only** in `core/auth`, sent as `Authorization: Bearer`. Never in `localStorage`, `sessionStorage`, IndexedDB or a readable cookie.
- **Refresh token:** an **httpOnly, Secure, SameSite=Strict cookie** scoped to the auth path. JavaScript never sees it. Restoring the session after a reload and refreshing after a `401` both call the refresh endpoint.
- **Backend dependency:** how web clients carry tokens is still an open decision in the backend's `AGENTS.md`, and its auth is designed around bearer tokens for mobile. The web refresh cookie needs a backend change. Until the spec shows it, don't build the refresh flow against a guessed contract. Ask.
- Refresh tokens rotate on every use. Serialize refreshes across tabs with the Web Locks API, and broadcast logout with a `BroadcastChannel`.
- On logout or a failed refresh: clear the token, clear the Query cache, remove user-scoped storage, go to sign in. Show the "session expired" state when the session ended without an explicit logout.
- Public auth endpoints are rate limited **per email**. A `429` comes with code `RATE_LIMIT_EXCEEDED` and a `Retry-After` header. There is no design for this state yet, so ask before building its UI.

---

## 8. Hosting

- **Same origin.** In production one host serves the SPA and proxies `/api/**` to the Spring backend. There is no CORS. Locally, Vite's dev and preview servers proxy `/api` to `http://localhost:8080`.
- Every path that isn't `/api/**` serves `index.html` (SPA fallback). No app route starts with `/api`.
- The hosting config sets the security headers from `react-security` (CSP with `script-src 'self'`, `frame-ancestors 'none'`, HSTS, referrer policy). Keep the app compatible: no inline scripts, no `eval`, no third-party scripts.
- **No Supabase in the frontend.** The backend uses Supabase only as its Postgres database. The web client never uses a Supabase SDK, URL, key or MCP.

---

## 9. Other Project Decisions

- **i18n:** English only, but all user-facing text goes through react-i18next with typed keys. No language switcher.
- **Monitoring:** no analytics and no error reporting service. The reporting points from `react-error-handling` log to the console in development only. Adding a service needs the user's approval.
- **Browser support:** current and previous major versions of Chrome, Edge, Firefox and Safari, including Safari on iOS and Chrome on Android.
- **Accessibility:** WCAG 2.2 AA. Every screen works with keyboard only. Dialogs, menus, popovers and sheets come from `core/ui` (Radix). Drag & drop uses dnd-kit's keyboard sensor and screen reader announcements. Phones also get the "move to another column" sheet that Figma designs for card details.

---

## 10. Testing

All test types are expected. See `react-unit-testing` and `react-integration-testing` for the details.

| Type | Where | What's real |
|---|---|---|
| Unit | next to the file | Pure logic: reducers, mappers, schemas, utils. No DOM, no I/O, fake time, pinned non-UTC time zone. |
| Screen | next to the Screen | Screen and its children, rendered with props only |
| Feature | next to the Root | Root, view-model, queries, API functions, HTTP client, mappers. Network faked with MSW. |
| Route | `src/app` | The whole router at a URL, guards, loaders, not-found. Network faked with MSW. |
| E2E | `e2e/` | The built app in real browsers against a locally running backend |

- Write unit tests the adversarial way: list the break vectors first, then one test per distinct angle.
- MSW handlers return JSON shaped like the spec's DTOs, built with fixtures. No `vi.mock` of project modules.
- **E2E runs against the local backend backed by a local Docker Postgres. Never against Supabase** or any deployed environment. That backend setup doesn't exist yet (it's a backend task), so don't set up Playwright until it does. E2E isn't a merge gate. Run it only when the user asks or before a release.

### Commands

| Command | What it does |
|---|---|
| `npm run dev` | Vite dev server, proxies `/api` to `localhost:8080` |
| `npm run typecheck` | `tsc -b` over app and test tsconfigs |
| `npm run lint` | oxlint, including import boundaries |
| `npm run format:check` | Prettier |
| `npm test` | Vitest |
| `npm run build` | production build |
| `npm run api:sync` | copy `~/IdeaProjects/kanby/openapi/openapi.yaml` to `api/openapi.yaml` |
| `npm run api:generate` | generate schemas and types from `api/openapi.yaml` |
| `npm run e2e` | Playwright against the local backend |

Scripts that don't exist yet get added in the change that sets up the tool.

**The gates:** `typecheck`, `lint`, `format:check`, `test` and `build` must all pass before a commit.

---

## 11. Git Workflow

- **Commit as soon as each logical chunk of work is done** and all five gates pass. Don't batch several chunks, and don't wait until the end of the session.
- **Never commit** when a gate fails or couldn't run. Fix the problem first, or tell the user what is broken.
- **Commits stay local. Never `git push`;** the user pushes. Don't amend, rebase or rewrite existing commits unless asked, and never skip hooks (`--no-verify`).
- Use Conventional Commits: `type(scope): summary`, imperative, lowercase, no trailing period.
  - Types: `feat`, `fix`, `refactor`, `test`, `build`, `docs`, `chore`, `perf`.
  - Scope: a feature (`auth`, `boards`, `cards`, `labels`, `transfer`) or a concern (`core`, `ui`, `app`, `api`, `deps`).
  - Examples: `feat(boards): add column rename dialog`, `build: set up tailwind with figma tokens`, `chore(api): sync openapi spec`.
- Auth changes (`core/auth`, the HTTP client's auth handling) go into their own commits. A synced spec and its regenerated code go into one commit.
- Stage only the files that belong to the chunk. Never stage `.env*` files, secrets, or `.claude/settings.local.json`.

---

## 12. Open Decisions (Ask the User Before Implementing)

- The OpenAPI code generator.
- The backend change for the web refresh cookie.
- A backend profile that runs against a local Docker Postgres, needed for E2E.
- Designs for: rate limit (`429`), network error, offline, not-found page.
- Rate limiting for refresh and logout (still open on the backend).
- The final breakpoint values (verify them in Foundations).
- The hosting provider.
- Last write wins isn't stated in the backend's `AGENTS.md` yet (which puts `@Version` on every aggregate). Keep that rule in mind when reading the spec, and raise it if the spec asks clients for a version.

---

## 13. Skills Map

Load the matching skill before you start work in its area.

| Skill | Use it when |
|---|---|
| `react-project-structure` | Setting up the layout, adding a feature or a `core` module, wiring providers, adding a dependency, changing lint boundaries |
| `react-routing` | Adding a page or route, links, path or search params, loaders, auth guards, not-found and error pages, the dev proxy |
| `react-presentation-mvi` | Creating a screen, Root/Screen split, view-model hooks, reducers, forms |
| `react-screen-architecture` | Deciding where state lives, effects, Suspense, lists, responsive layout, focus, page titles, animations |
| `react-ui-components` | Any component that isn't a Root/Screen, design system work, tokens, icons, translations, accessibility (read with §5) |
| `react-data-layer` | Calling an endpoint, API functions, schemas, mappers, domain types, environment config (read with §6) |
| `react-server-state` | Queries, mutations, cache keys, invalidation, optimistic updates, pagination |
| `react-error-handling` | DataError, mapping statuses and error codes, error messages, error pages, retries |
| `react-security` | Register, sign in, log out, tokens, refresh, 401s, protected routes, redirects, XSS, storage, env variables (read with §7) |
| `react-unit-testing` | Tests for reducers, mappers, schemas, utils and other pure logic |
| `react-integration-testing` | Screen, feature, route and API tests with MSW, and Playwright E2E (read with §10) |
| `figma:figma-design-to-code` | Before every `get_design_context` call |

### Where Kanby deviates from the skills

| Skill says | Kanby |
|---|---|
| Backend at `/Users/philipplackner/IdeaProjects/cardigan`, spec in `app/src/test/resources/openapi/`, copied to `api/openapi.json` (`react-data-layer`, `react-integration-testing`) | Backend at `~/IdeaProjects/kanby`, spec at `openapi/openapi.yaml`, copied to `api/openapi.yaml` (§6) |
| Example token names, Geist fonts, breakpoints 640/1024, frames 390/834/1440 (`react-ui-components`, `react-screen-architecture`) | Tokens from Kanby's Foundations, IBM Plex, Scale mode by pointer type, frames 390/768/844/1440 (§4, §5) |
| No "Move to…" UI besides drag & drop (`react-screen-architecture`) | Phones get the "move to another column" sheet that Figma designs (§9) |
| E2E against the local backend (`react-integration-testing`) | Local backend backed by a local Docker Postgres, not set up yet (§10) |
| Auth with registration, login, refresh, logout (`react-security`) | Same, plus the "session expired" state. Refresh cookie needs a backend change first (§7) |
