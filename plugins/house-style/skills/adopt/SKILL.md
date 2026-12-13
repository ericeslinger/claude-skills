---
name: adopt
description: Bring one of Eric's repos onto the shared house practices, or audit one that drifted — wire the PRACTICES.md SessionStart hook, replace the repo's hand-copied review agent and merge rules with the shared ones, and reduce its CLAUDE.md to what is specific to that repo. Use when asked to adopt, sync, audit or de-duplicate a repo's Claude rules against house-style, or when a repo's CLAUDE.md restates rules that live in ericeslinger/claude-skills.
---

# Adopt the shared practices in a repo

The aim is subtraction. After this, the repo holds only what is true of
that repo alone, and everything else arrives from
`ericeslinger/claude-skills` at session start, so a change made there
once reaches every repo without touching them.

Do it as one PR in the target repo, through that repo's normal loop.
Read `PRACTICES.md` and the repo's whole `CLAUDE.md` first.

## 1. Wire the delivery

In the repo's `.claude/settings.json`, keep the marketplace and plugin
entries, turn on auto-update, and add the fetch as a SessionStart hook
(beside the repo's own setup hook, if it has one):

```json
{
  "extraKnownMarketplaces": {
    "ericeslinger": {
      "source": { "source": "github", "repo": "ericeslinger/claude-skills" },
      "autoUpdate": true
    }
  },
  "enabledPlugins": { "house-style@ericeslinger": true },
  "hooks": {
    "SessionStart": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "curl -fsSL --max-time 15 https://raw.githubusercontent.com/ericeslinger/claude-skills/main/plugins/house-style/PRACTICES.md || echo 'house-style: PRACTICES.md could not be fetched. Without it this session has no merge authority: open PRs, do not merge, and tell Eric.'"
          }
        ]
      }
    ]
  }
}
```

This line never changes again; what it fetches does. It works the same
on a laptop and in a cloud session, and it does not depend on the
plugin being installed.

The plugin (skills, and the `house-style:pr-review` agent type) loads
on a laptop once the folder is trusted. **A cloud session does not load
a repo-declared plugin.** To have it there, the cloud environment's
setup script installs it at user scope, once per environment rather
than per repo:

```
claude plugin marketplace add ericeslinger/claude-skills || true
claude plugin install house-style@ericeslinger || true
```

(2026-12-13: run by hand in a cloud container, these install the plugin
and a fresh `claude` process then lists its skills. Running them from a
setup script is the untested step.) Without it, cloud sessions still
get PRACTICES.md, which says where to fetch the reviewer's brief and
the references.

## 2. Replace the review agent

Delete `.claude/agents/pr-review.md` (or whatever the repo calls its
copy). Move what was specific to this repo, and only that, into
`.claude/review-checklist.md`: the invariants to check one by one, the
documents to read for particular paths, anything to flag for Eric
beyond the shared list. A short list of bullets. The shared agent reads
it at the PR head.

Before deleting, diff the repo's copy against the shared brief. A
general lesson the copy learned and the shared brief lacks goes
upstream first (`/house-style:revise-conventions`), not into the
checklist.

## 3. Reduce CLAUDE.md

Delete the sections that restate PRACTICES.md or a reference file: the
PR/review/merge loop, the merge-authority paragraphs, generic
cloud-session notes. Keep, in the repo:

- **Gates**: what `gate` and `e2e` run here; for a repo with more than
  one target, the table mapping paths to gates, marking which gates
  cannot run in a cloud session.
- **Invariants** and everything else particular to the product.
- **Cloud facts that are this repo's own**: pinned versions, port
  numbers, lock paths, memory ceilings.
- A section in exactly this form:

```markdown
## House style

Shipping (PR, review agent, merge) and the general working rules are
in house-style PRACTICES.md, fetched at session start by the hook in
`.claude/settings.json`. They are not restated here. If PRACTICES.md
is not in context and cannot be fetched, open PRs but do not merge.

### Where this repo differs from house style

- <rule changed> (<date>): <what this repo does instead, and why>.
```

Write "Nothing." under the heading if nothing differs. Remove any
sentence saying this `CLAUDE.md` outranks the plugin wholesale; it
outranks it where it names a difference.

A difference the repo records that is really a better rule for
everyone is not a difference. Send it upstream and delete it here.

## 4. Shapes that need more than the default

- **A fork with an upstream other people use.** State in `CLAUDE.md`
  which remote is the fork and which is upstream. The fork rule in
  PRACTICES.md applies and cannot be loosened here. Check that no
  script, hook or doc in the repo pushes to or opens PRs on upstream.
- **A native or device target** (Android app, Playdate build). The gate
  table must say, per path, which gate applies and whether a cloud
  session can run it. PRs touching a path it cannot gate stay open for
  a machine that can.

## 5. Verify, then say what moved

- Run the hook command by hand; it prints PRACTICES.md.
- `.claude/settings.json` parses; the repo's own setup hook still runs.
- Nothing remains in `CLAUDE.md` that PRACTICES.md also says: search it
  for "merge", "review agent", "Blocking".
- In the PR body, list what was deleted as duplicate, what went to the
  checklist, what was sent upstream, and every rule where the repo's
  old text and PRACTICES.md **disagreed**. Those are Eric's to settle:
  do not resolve a real disagreement by deleting one side quietly.

## Auditing later

Run steps 3 and 5 read-only and report: restated rules, a local review
agent that reappeared, a missing hook, undated differences.
