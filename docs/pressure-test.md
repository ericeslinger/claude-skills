# Pressure test

_Seeded 2026-08-17 when the repo was created, from a devil's-advocate
pass over every candidate assertion. Its purpose is to keep rejected
platitudes from being re-added by a future session that thinks they were
simply overlooked._

## The test

An assertion earns a place in this repo only if a competent Claude
session would plausibly do **otherwise** by default. Four questions,
all four must pass:

1. **Counterfactual** — delete the line; does any session behave
   differently?
2. **Falsifiable** — can a reviewer point at a file and say "this
   violates it"?
3. **Load-bearing** — does something break, or a known bug recur, if it
   is ignored?
4. **Right altitude** — durable *why* in Principle, current technique in
   Practice.

Anything that fails is not neutral. It is a tax on every session that
loads this repo.

## Rejected — already the default, or unfalsifiable

These were considered and cut. Do not re-add them.

| Candidate | Why it was cut |
| --- | --- |
| "Use TypeScript with strict mode" | Default in every project template Claude would produce. |
| "Write clear commit messages" | Default behavior; the *specific* rules (no tool banners, reference backlog ids) survived and are in `shipping.md`. |
| "Don't commit secrets" | Default, and enforced by tooling, not by a convention doc. |
| "Handle errors properly" | Unfalsifiable. The narrow version — typed platform error codes, specs assert the code not the message — survived. |
| "Prefer async/await over callbacks" | Default. |
| "Follow DRY / SOLID" / "keep code clean" | Unfalsifiable; nobody has ever been shown a file and agreed it violates SOLID. |
| "Write tests for edge cases" | Vacuous. The falsifiable version — a colocated spec per non-trivial file, no transitive credit — survived. |
| "Use meaningful variable names" | Default. |
| "Add JSDoc to public functions" | Not observably true in the reference repos; would have been invented. |
| "Set up ESLint with recommended rules" | **None of the three repos has ESLint.** Asserting it would have been fabrication. `repo-layout.md` says so explicitly, because the absence is the surprising part. |
| "Use environment variables for configuration" | Default, and the actual practice (committed emulator placeholders, real keys pasted at deploy) is repo-specific. |
| "Keep functions small" | Unfalsifiable. The falsifiable neighbor — one handler per file, `index.ts` is wiring only — survived. |
| "Use semantic HTML" | Subsumed by the a11y rules, which are falsifiable and enforced by the axe journey in `npm run e2e`. |
| "Document your architecture decisions" | Too generic to change behavior. Replaced by the concrete practice: stable backlog ids, `DECIDED <date>; do not relitigate` markers, status describing what the code does today. |

## Survived, but narrowly — and why

- **"Use zod."** On its own this is close to a default for TypeScript
  projects and would have been near-worthless. It survives only in its
  non-default form: zod as the *single* source of truth shared by every
  boundary, enforced at the callable wrapper, and — for collections the
  client writes directly — **generated** into the Firestore rules with a
  `--check` drift gate in `npm run gate`.

  _Revised 2026-08-17 (Eric)._ The first draft asserted the rules
  codegen unconditionally, which was wrong: in a design where every
  write goes through a function, `allow write: if false` is already the
  strongest statement and a generated validator is dead rules. The
  entry now turns on a prior decision — the write path, chosen per
  collection — and explicitly rejects "it saves writing create/update
  handlers" as a reason, since Claude writing the code makes code
  volume a weak cost next to control surface.

- **"Validate input at the boundary."** Generic on its own. What earns
  the space is the *ordering* — auth before parse, so anonymous callers
  learn nothing about the argument shape — and the structural claim that
  a single wrapper is the only way an endpoint gets defined. Both are
  non-obvious and both are checkable.

- **"Write end-to-end tests."** Claude will write Playwright tests if
  asked. What is counter-default: one spec per *journey* rather than per
  page, the shell script owning the whole stack instead of Playwright's
  `webServer`, port and database isolation from the dev stack, and the
  axe journey failing the build. Those specifics are the content.

- **Markdown hard-wrapped at ~75 columns.** Weakest entry in the repo:
  purely cosmetic, and one reference repo's README violates it in
  tables. It survives on counterfactual grounds only — Claude writes
  unwrapped paragraphs by default, and the three repos are visibly
  wrapped — and it is labeled cosmetic where it appears. If it ever
  needs to be cut to make room, cut it first.

- **"Ambient inputs enter as parameters."** Standard testability advice,
  which is a strike against it. It survives because Claude demonstrably
  does sprinkle `new Date()` through handler bodies, and because in
  these projects it is load-bearing for a specific reason: the domain
  clock is a database value, so a naked `new Date()` is not merely hard
  to test, it is *wrong*.

## Rejected ways of keeping repos in sync (2026-12-13)

How the shared practices reach a session was chosen against these. Do
not switch to one without new evidence.

| Candidate | Why it was cut |
| --- | --- |
| Rely on the repo-enabled plugin alone | A cloud session does not add marketplaces from a repo's `extraKnownMarketplaces`, so the plugin was never loaded there; the README claimed otherwise for four months. Checked in a live cloud session. |
| Deliver PRACTICES.md from a hook inside the plugin | Same gap, and it would double up with the per-repo fetch wherever the plugin does load. One delivery path. |
| `@import` the shared file from each repo's `CLAUDE.md` | Imports take local paths only; there is no URL import, and a plugin's cache path is not a documented target. |
| Vendor a copy into each repo (submodule, sync script, sync workflow) | A copy is the problem being solved, and the repos have no CI minutes to run a sync. |
| Share the toolchain setup hook as a script fetched and run at session start | Fetching prose into context is one thing; piping a public repo's `main` into a shell in seven private repos on every session is another. This repo stays documentation-only. The hook's steps and scars are written down in `cloud-sessions.md`; the script stays per repo. |
| A table of every project and its merge profile, kept here | Repo-specific, so it belongs in the repos. The shapes (fork, native target) are here; each repo's `CLAUDE.md` says which it is. Gradebook is named because the fork rule is the one a repo must not be able to loosen. |
| Hold schema changes and migrations for Eric before merge | Was the rule (2026-10-05). Three repos retired it independently; replaced by the reviewer's `For Eric to read:` line repeated at the merge. |
| Let Claude merge PRs in this repo | Not asked for, and `main` here is the instruction source for every other repo. The human merge is the control. |

## Retired defaults

A default that was replaced. Do not offer it as the default again
without new evidence.

| Former default | Why it was retired |
| --- | --- |
| Firebase Hosting as the default host | Was the default (2026-08). Retired 2026-12-16 by Eric: a Cloudflare Worker in front is permanent. Mossgoblin and overstory had already moved; a static host makes every short link, public page and same-origin route a workaround. Do not offer it as the default again. |

## UI design rules (2026-12-14)

`ui-design.md` came from an outside guide Eric asked to adopt, not from
the repos. It passes the test on its own terms: every smell in it is
something a session demonstrably does by default, and each can be
pointed at in a template. What was rejected on the way in:

| Candidate | Why it was cut |
| --- | --- |
| Fold the UI checks into `pr-review` | That reviewer reports only what it can prove fails. Judgement about what an element communicates would dilute it, and it reads diffs, where most of these smells are invisible. Hence a second agent with its own verdict line. |
| Import the guide verbatim | It explains at length why models do this; a session needs the rule and the recognisable shapes. Restated at about a third the length, with a link. |
| Drop the "tasteful over-correction" smell as too subjective | Without it a list of banned looks just selects the next most average look. It is also why the reviewer is forbidden to prescribe an aesthetic. |
| Name fonts, hex values and icon sets to use | Repo-specific, and it would become the new monoculture. The repo's own design docs and tokens outrank the file. |
| Have the UI reviewer start the app to take screenshots | Collides with a running e2e stack on a shared container. The coding agent, which has just run e2e, supplies them; without them the reviewer says it judged from code only. |

## Entries whose value is scar tissue

The strongest content in the repo. Each records a real failure:

- `typecheck:spec` as a separate gate step — vitest strips types, so
  type errors inside specs are invisible to the suite.
- `npx firebase`, never a global binary — stated in two repos' CLAUDE.md
  independently.
- The deploy dry-run that stages a production-only install and
  `import()`s the bundle — catches the workspace-dependency-not-inlined
  failure that only appears in the cloud build.
- `@for` must track a stable identity — a 34-edit sweep across 15
  templates after NG0956.
- Identity is the auth uid, never email — gradebook migrated a
  production database to undo the alternative.
- Import platform statics via subpaths — loader interop drops inherited
  statics, and it fails at runtime rather than at build.
- Emulator-only triggers must be structurally absent from the production
  bundle, with the dry-run asserting it.

When adding to this repo, aim for this category.
