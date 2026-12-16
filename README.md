# claude-skills

> [!IMPORTANT]
> **This repository is public.** It is public on purpose: a private
> marketplace cannot be reached from cloud sessions, whose git
> credentials are scoped to the repositories attached to the session.
>
> Everything committed here is world-readable, forever, including in git
> history. **No secrets, no credentials, no API keys, no project ids, no
> customer or student data, no internal URLs.** If a convention needs to
> reference something private, describe the *shape* of it and leave the
> value in the private repo that owns it. Repo-specific rules belong in
> that repo's `CLAUDE.md` anyway — see [CLAUDE.md](CLAUDE.md).

Eric Eslinger's house style, packaged as a Claude Code plugin so every
session — laptop, cloud, or scheduled — starts already knowing how these
projects are built.

It replaces the sentence "look at repo X for an example of how I like to
work."

## What's in it

One plugin, `house-style`:

| Piece | What it does |
| --- | --- |
| [`PRACTICES.md`](plugins/house-style/PRACTICES.md) | How work ships in every project: the PR, review agent, merge loop; when to stop and ask; the fork rule; the working rules that hold whatever the stack. **Every session loads it at start**, fetched from `main`. The one copy. |
| `house-style:pr-review` (agent) | The review agent every project spawns on its PRs. What is specific to a repo is that repo's `.claude/review-checklist.md`. |
| `house-style:ui-review` (agent) | A second reviewer for PRs that change what a person sees. Judges against `ui-design.md`: every element shows state, hierarchy or the next action, and the eight "AI smells" are the usual ways that fails. |
| `/house-style:conventions` | The stack conventions. A short index plus reference files read on demand. |
| `/house-style:adopt` | Brings a repo onto the shared practices, or audits one that drifted. |
| `/house-style:new-project` | Scaffolds a new Angular + Firebase monorepo to the standard. |
| `/house-style:revise-conventions` | Opens a PR against this repo when Eric's opinions change, or when one project learns something the others need. |

The conventions cover: the Angular + Firebase stack behind a Cloudflare
Worker, and the Firestore vs Postgres decision rule; monorepo layout
with a shared zod contract; choosing per collection between
function-mediated and direct client writes; the unit-spec/e2e gate
ladder; frontend and accessibility rules; UI design (the
motivated-element rule); the documentation practice; shipping; and what
bites in cloud sessions.

Reference implementations: overstory (Overstory Social, once
hubbub-club), [gradebook](https://github.com/ericeslinger/gradebook)
(stubgrub), [armature](https://github.com/ericeslinger/armature) (Armature),
[mossgoblin](https://github.com/ericeslinger/mossgoblin) (Mossgoblin).

## How it stays in sync

A rule lives in one place and projects point at it instead of copying
it.

- **Change it once, here.** A merge to `main` is live in every project
  at its next session: `PRACTICES.md` is fetched from `main`, and the
  plugin carries no version string, so every commit is an update.
- **A project's `CLAUDE.md` holds only what is true of that project**:
  its gates, its invariants, and a dated list headed "Where this repo
  differs from house style". It overrides a shared rule by naming it,
  not by restating a loop that then goes stale.
- **Lessons flow back.** A session that learns something general in one
  project opens a PR here rather than editing that project's copy.

## Install

### In a project

Commit this to the project's `.claude/settings.json` (the `adopt` skill
does it, and the rest of the migration):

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

The hook is what reaches every session, laptop or cloud, with or
without the plugin. The plugin entries add the skills and the review
agent on a laptop, once the folder is trusted.

### In cloud sessions

**A cloud session does not load a plugin from a repo-declared
marketplace** (corrected 2026-12-13; this README used to say it did).
The hook above still delivers `PRACTICES.md`, which tells the session
where to fetch the reviewer's brief and the references. To get the
plugin itself, add to the cloud environment's setup script:

```
claude plugin marketplace add ericeslinger/claude-skills || true
claude plugin install house-style@ericeslinger || true
```

### For every project on one machine

```
/plugin marketplace add ericeslinger/claude-skills
/plugin install house-style@ericeslinger
```

Turn on auto-update for the marketplace in `/plugin`, or run
`/plugin marketplace update` to pull changes.

## Editing it

**Claude has standing permission to open pull requests against this
repo** when Eric states a new general preference, reverses an old one,
when the docs are contradicted by how the code actually works, or when
one project learns something the others need. See
[`revise-conventions`](plugins/house-style/skills/revise-conventions/SKILL.md).
Claude does not merge them.

Two rules keep this repo worth loading:

1. **Principle vs Practice.** Every entry separates the durable *why*
   from the current technique. When a better tool arrives, the Practice
   is replaced and the Principle survives.

2. **The pressure test.** An assertion earns its place only if a
   competent Claude session would plausibly do otherwise by default —
   it must be counterfactual, falsifiable, and load-bearing. Everything
   else is a tax on every session that loads this repo.
   [`docs/pressure-test.md`](docs/pressure-test.md) records what was
   cut and why, so the platitudes stay cut.

## Layout

```
.claude-plugin/marketplace.json     the marketplace catalog
plugins/house-style/
  .claude-plugin/plugin.json
  PRACTICES.md                      loaded by every session; capped
  agents/pr-review.md               the shared review agent
  agents/ui-review.md               the UI reviewer, for PRs that touch UI
  skills/conventions/SKILL.md       index — always short
          references/*.md           loaded on demand
  skills/adopt/SKILL.md
  skills/new-project/SKILL.md
  skills/revise-conventions/SKILL.md
docs/pressure-test.md               the standard, and the rejection ledger
CLAUDE.md                           for Claude working IN this repo
```
