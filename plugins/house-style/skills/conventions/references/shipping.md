# Committing, pushing, deploying

## The gate ladder

**Principle.** Each irreversible step gets a check proportional to how
hard it is to undo.

**Practice.**

| Before you | Run |
| --- | --- |
| commit | `npm run gate` |
| push to your own branch | nothing more: the gate was green at the commit |
| open or merge a PR | `npm run e2e` |
| deploy functions | `scripts/deploy-functions.sh --dry-run` |
| deploy the Worker | `npx wrangler deploy --dry-run` |

Pushing no longer waits for e2e (2026-12-13, generalized from
mossgoblin, where Eric agreed it 2026-11-16 after a container restart
lost a finished, unpushed change). A repo with more than one target
maps paths to gates in its `CLAUDE.md`; rows add up.

Do not commit on a red gate and do not describe an unrun gate as
passing. If a suite is failing for a reason unrelated to your change,
say which suite and why, and let Eric decide.

## Git, PRs, review and merging

Not here. The loop (branch, gate, PR, review agent, merge, clean up),
the fork rule and the stop-and-ask list are in
[PRACTICES.md](../../../PRACTICES.md), which every session loads at
start. It is the only copy; do not restate it in a repo.

## Firebase CLI

**Principle.** The toolchain version is part of the build. A globally
installed CLI is an unpinned dependency that differs per machine and
per CI runner.

**Practice.** **Always `npx firebase`**, resolving the `firebase-tools`
pinned in the root devDependencies. Never a standalone or globally
installed `firebase` binary. This is stated in more than one repo's
CLAUDE.md because it has bitten more than once.

## Deploying

**Principle.** What is on the deploy branch is what is live. A deploy
that waits for someone to remember it drifts from the code; one that
runs from a feature branch ships what nobody reviewed.

**Practice (2026-12-16, from mossgoblin).** The deploy branch is `main`,
and a merge to it deploys: `.github/workflows/deploy.yml` runs
`scripts/deploy.sh` (rules, functions, then the Worker). Where there is
no CI it is the repo's only workflow. Nothing deploys from a pull
request. Overstory differs: production deploys from `prod`, through a
release PR from `main` that is Eric's.

## Deploying functions

**Principle.** The thing that breaks a functions deploy is almost never
the code — it is the *packaging*: a workspace dependency that resolved
locally and does not exist in the cloud build. Prove the bundle loads
under production conditions before shipping it.

**Practice.** `scripts/deploy-functions.sh --dry-run` reproduces what
the cloud builder does with the uploaded source: stage the built output
plus its `package.json` into a temp dir, `npm install --omit=dev`, then
`import()` the bundle and assert the expected function exports are
present. That proves the workspace packages really were inlined by the
bundler and that the export set has not drifted.

The dry run is part of `npm run gate`, so packaging breakage is caught
at commit time, not at deploy time.

## Test-only code must be structurally absent from production

**Principle.** A development affordance that ships is a vulnerability.
"It checks a flag at runtime" is weaker than "it does not exist in the
artifact," and only the second is provable.

**Practice.** Emulator-only triggers (a forced tick, a seed hook) are
`undefined` outside the emulator environment, and the deploy dry-run
asserts they are not in the production bundle. Seed scripts carry hard
production guards. Test helpers live in a directory production code
never imports, so the bundler never reaches them.

## Migrations and operational scripts

**Principle.** Anything that touches production data is a reviewable
artifact, runs read-only first, and is kept after it has run.

**Practice.** A `migrations` package with numbered, individually
runnable migrations and a runner that **defaults to a dry run** and
requires `--apply` to write. Operational one-offs (provision users,
export auth, sanitize records, purge strays) live there too as named
scripts rather than as pasted snippets — they get run again.
