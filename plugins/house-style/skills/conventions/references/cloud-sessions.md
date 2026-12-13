# Cloud sessions (Claude Code on the web)

Checked against armature and mossgoblin, which hit each of these
independently and then copied fixes back and forth by hand. This file
replaces the copying. Everything here is Practice, dated 2026-12; the
container changes under us, so correct this file when it does.

**Principle.** The provisioned container is close to a repo's toolchain
but not quite it, and its network policy is not ours to change. The
session sets itself up, idempotently, and a gate that fails only in the
cloud is a setup problem before it is a code problem.

## The repo's own SessionStart hook

Each repo keeps `.claude/hooks/session-start.sh`, registered in
`.claude/settings.json`, because it pins that repo's versions. It exits
at once unless `CLAUDE_CODE_REMOTE=true`. The steps, in order:

1. **Node.** If the container's Node is below what the Angular CLI
   accepts, fetch the wanted version once into a cache directory,
   **verify it against the published checksums**, put it first on
   `PATH`, and append the export to `$CLAUDE_ENV_FILE` so later shells
   have it.
2. **The proxy's CA.** Outbound HTTPS goes through an agent proxy with
   its own CA, which Node does not trust. Export `NODE_EXTRA_CA_CERTS`
   pointing at the proxy's bundle (also to `$CLAUDE_ENV_FILE`), or
   `ng build`'s font inlining and firebase-tools fail on TLS.
3. **`npm ci`.**
4. **Playwright.** The pinned `@playwright/test` asks for browser
   revisions the container does not carry. Symlink the preinstalled
   browser **directory** under the revision name the pinned build
   expects. Do not link a binary by its inner path: that broke when the
   container's layout moved from `chrome-linux/` to `chrome-linux64/`.
   **Never run `playwright install`.**

If a gate fails on one of these, the hook did not run; run it by hand
with `CLAUDE_CODE_REMOTE=true`. Do not start a second `npm ci` while
the hook's is still going.

## GitHub

`gh api` (REST) and nothing else. `gh pr`, `gh issue` and everything
that needs GraphQL are refused. Open a PR with
`gh api repos/{owner}/{repo}/pulls`, comment with
`.../issues/{n}/comments`, merge with
`gh api -X PUT .../pulls/{n}/merge -f merge_method=merge`. Page by
hand (`per_page=100&page=N`); `--paginate` can stop after one page.

## Running the gates there

- **One e2e run at a time.** Other sessions and subagents on the
  container share its ports. `scripts/e2e.sh` takes a `flock` on a
  fixed path in `/tmp`, or the caller wraps the run in one. Do not run
  the gate or a build alongside e2e on a small container: memory is the
  limit, and the kernel kills a browser renderer mid-journey.
- **firebase-tools ignores `NO_PROXY`** and sends emulator-to-emulator
  calls on 127.0.0.1 through `HTTPS_PROXY`, where they come back
  "request blocked". `scripts/e2e.sh` starts the emulators with the
  proxy variables unset.
- **Journeys never drive the Google sign-in popup.** The SDK loads a
  script from a host the proxy blocks before it opens one. Journeys
  sign in by password; the Google path is checked against the auth
  emulator's REST API.
- **Do not `pkill -f` a broad pattern**: it can match and kill your own
  shell. Stop what you started by pid.
- **Push once the gate is green.** The container is ephemeral; a
  restart takes unpushed commits with it.

## Why the plugin may be missing

A cloud session does not add the marketplaces a repo lists under
`extraKnownMarketplaces` (there is no trust dialog to accept), so a
repo-enabled `house-style` plugin is not loaded there unless the cloud
environment's setup script installs it. PRACTICES.md still arrives,
because the repo's SessionStart hook fetches it; it says where to fetch
the rest. See the `adopt` skill for both pieces.
