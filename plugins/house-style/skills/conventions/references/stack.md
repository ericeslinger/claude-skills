# Stack and storage

## The default stack

**Principle.** One language across the whole system, no server to
operate, and two vendors with one job each: Firebase for data, auth and
functions, Cloudflare for the edge. The cost of context switching
between runtimes and hosting models is higher than whatever a
best-of-breed component buys.

**Practice (2026-08; hosting 2026-12-16).**

| Layer | Choice |
| --- | --- |
| Frontend | Angular (v22+), standalone components, signals, no zone.js |
| Hosting | Cloudflare Worker with Workers Static Assets, in front of Cloud Functions (below) |
| Auth | Firebase Auth — the uid is the identity everywhere |
| Backend | Cloud Functions for Firebase, TypeScript, ESM, Node 22 |
| Store | Firestore by default; Postgres when relational (below) |
| Contract | zod, in a shared workspace package |
| Unit tests | vitest (jest only where it is already there — legacy) |
| E2E | Playwright against the real emulator stack |
| Package manager | npm workspaces |

Do not propose React, Next.js, Svelte, Vue, Supabase, Prisma, tRPC,
or a container-hosted Express service in a new project here. If one of
them is genuinely the right answer for a specific problem, make the
argument explicitly and get a decision — do not slide it in.

## Hosting: a Worker in front

**Principle.** The app is served from one origin that is ours to
program. Short links, a public page with link-card tags, a proxy, a
server route the app calls: each is a few lines at the edge, on the
app's own domain, with no CORS and no second hostname. A host that only
serves files and rewrites to functions makes every one of those a
workaround.

**Practice (Eric, 2026-12-16: the Cloudflare-over-Firebase-Hosting
preference is permanent).** Retires Firebase Hosting as the default
(2026-08). Mossgoblin (`infra/worker`) and overstory
(`infra/worker-ssr`) both run this way; the bullets below are
mossgoblin's shape unless they name overstory, which differs in
committing its deployment values to `wrangler.toml` and in serving
every request through its SSR Worker. This sets the default for
a new project and for any repo that changes its hosting; it does not
by itself move a repo still on Firebase Hosting (armature, gradebook,
the strange-seas console).

- **`infra/worker/`**, with `wrangler.toml` and `src/index.ts`. Its
  `[assets]` block serves the Angular browser build;
  `not_found_handling = "single-page-application"` gives a SPA its
  fallback. `run_worker_first` lists only the server routes, so every
  other request is a static asset and never runs the script.
  `workers_dev = false` and `preview_urls = false`: either would be a
  second public copy of the app.
- **Server routes go to Cloud Functions.** The script forwards a route
  to the function named for it, at `FUNCTIONS_ORIGIN/<function><path>`,
  with `x-forwarded-host` and `-proto` set and `redirect: 'manual'`.
  The route table is one JSON file, read by the Worker and by the e2e
  static server that stands in for it, so journeys reach functions the
  way production does. A prefix missing from `run_worker_first` is
  served the SPA instead, so the comment beside the table says to keep
  the two in step.
- **Routes the Worker answers itself** (a proxy, a short link, a key
  service) are modules beside it, each with its own spec. The Worker is
  code: its specs and its typecheck are in `npm run gate`, and so is
  `npx wrangler deploy --dry-run`.
- **Public pages.** One or a few public pages (a share page, an event
  page with Open Graph tags) are HTML rendered by one function at a
  Worker route (mossgoblin's `publicShare`). Full Angular SSR, built for
  Workers, only when many pages must be public and indexable
  (overstory, with `run_worker_first = true`).
- **The deploy passes the deployment in.** `scripts/deploy.sh` runs
  `npx wrangler deploy --domain <domain> --var NAME:value` (functions
  origin, project id), so `wrangler.toml` names no deployment. Worker
  secrets are set once by hand with `wrangler secret put`, never
  through the deploy. The web config is built into the app by the
  deploy (`--define`): there is no `/__/firebase/init.json` without
  Firebase Hosting. localhost is still the emulators and anywhere else
  is still the real project, with no switch.
- `wrangler` is a root devDependency, run with `npx`, like
  `firebase-tools`.

## Identity

**Principle.** One identifier for a person, chosen by the auth system,
used unmodified everywhere. Identity derived from mutable
user-controlled data (email, username) leaks into every key and every
rule, and every change of it becomes a migration.

**Practice.** `request.auth.uid` is the identity in rules, documents,
SQL, and logs. Never key on email, never normalize with `.lower()`.
Personally identifying fields live in one profile record, read through a
backend endpoint, not client-readable in bulk.

Gradebook migrated an entire production database off email keys to get
here (`docs/archive/`, the `v2` cutover). The cost is known; do not
re-incur it.

## Firestore vs Postgres

**Principle.** Pick the store from the *shape of the queries the product
needs*, not from familiarity. Document stores are excellent at "fetch
this aggregate by id" and bad at "compute a set by traversing
relationships." Choosing wrong is a rewrite, so choose it explicitly and
write down the reason.

**Practice — Firestore is the default.** It is the right answer when:

- reads are mostly by known id, or by a small number of indexable
  fields;
- the aggregates are self-contained (a course, a module, a document
  with its subcollections);
- realtime listeners on documents are a feature, not a workaround;
- the client can read data directly under rules, which removes a whole
  backend tier.

**Reach for Postgres when the model is genuinely relational:**

- **graph traversal or closure** — "everything reachable from X through
  edges," transitive membership, stratified composition. Overstory's
  club algebra is the worked example: it needs recursive closure over
  club→club edges to answer a single visibility question, which
  Firestore cannot express without denormalizing the entire graph into
  every document;
- **set operations across collections** — joins, `IN` against another
  query's result, aggregate integrity across rows;
- **multi-row invariants** inside one transaction, where correctness
  depends on rows the write does not name;
- **ad-hoc analytical queries** the product will need and nobody can
  enumerate in advance as indexes.

Mixed is fine and normal: Firestore for aggregates, Postgres for the
relational core. What is not fine is denormalizing a graph into
Firestore documents to avoid admitting the model is relational — that
trade buys write amplification and consistency bugs forever.

**Practice — when Postgres wins.** Prefer Firebase Data Connect (Cloud
SQL Postgres) so data, auth, and deploy stay with Firebase, and keep
the escape hatch honest: it is real Postgres, so leaving is a data
export, not a rewrite. Local dev runs Postgres in Docker Compose, shared
by the emulators and the functions, so there is exactly one database
under the local stack.

Raw SQL against Data Connect tables tracks the snake_case tables that
generation produces from the GraphQL schema; inserts supply `id` and
`created_at` explicitly, because the schema-level `@default` is applied
by the service layer, not the database.

## Domain clocks

**Principle.** If the product has a domain notion of time — a period, a
tick, a term, an edition — that clock is a value in the database, and
domain logic reads it. Wall-clock time is an input at named seams, not
an ambient fact. Otherwise tests can only be written by lying to the
system clock, which is a thing you will regret on a shared machine.

**Practice.** A table/collection is the authoritative clock; domain
logic keys off the latest recorded tick. Wall time enters only through
explicitly named modules (edition math, TTLs, `created_at`) and always
as a `now` parameter. Dev and test advance the *logical* clock, never
the system clock. A naked `new Date()` inside handler logic is a review
smell.
