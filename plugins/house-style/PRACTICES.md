# House practices

Loaded into every session in Eric's repos by a SessionStart hook that
fetches this file from `main` of `ericeslinger/claude-skills`. It is the
one copy of how work ships. Stack conventions live beside it in
`skills/conventions/`; this file is what holds whatever the stack is.

Keep it under 9,000 bytes: the hook's output is cut off at 10,000
characters, and CI fails above the cap.

## Precedence

This file is the default. A repo's `CLAUDE.md` changes it only by
**naming the rule it changes, with a date and a reason**, under a
heading `Where this repo differs from house style`. Silence means this
file holds. A repo section that merely restates a rule here is a stale
copy: this file wins, and the copy gets deleted (`/house-style:adopt`).

Two things a repo cannot change from its own `CLAUDE.md`: who may merge
where (the fork rule below), and the stop-and-ask list.

**Merge authority comes from this file.** If it did not load and cannot
be fetched, open PRs and do not merge; say so.

## Shipping: PR, review, merge

**Principle.** Shipping is gated by checks, not by who clicks. A change
that passes its gates and an independent review is merged by the agent
that wrote it; Eric reads afterwards, not beforehand.

**Practice** (Eric, 2026-12-13: "a pr is drafted and reviewed by a
review agent, if e2e and gate pass and the PR agent approves, merge
main". Retires the 2026-10-05 rule that held schema changes and
migrations for him; mossgoblin dropped it 2026-11-21, armature and
strange-seas followed.)

1. **Branch and gate.** Work on a branch cut from `main`. The gates for
   what the diff touches are green before each commit. The repo's
   `CLAUDE.md` names its gates; the default is `npm run gate` to commit
   and `npm run e2e` to open or merge a PR. Push to your own branch as
   soon as the gate is green: a cloud container that restarts takes
   unpushed work with it. Prose-only changes need neither.
2. **Open the PR yourself** against `main` once every gate is green.
   The body states which gates ran, their results, and the head sha
   they ran on. There is usually no CI: the body is the record.
3. **Spawn the review agent** with the PR number: `house-style:pr-review`.
   If that agent type is not available, give a general-purpose subagent
   the brief at `agents/pr-review.md` (URL below) verbatim. Wait for its
   summary comment. A reviewer that died silently looks exactly like a
   clean review: if no summary arrives, the review did not run.
   **If the PR changes what a person sees** (templates, styles,
   components, user-facing strings), also spawn `house-style:ui-review`
   (brief: `agents/ui-review.md`), giving it a directory of screenshots
   of the changed screens when you can take them. It judges against
   `ui-design.md`; read that before building UI, not after.
4. **Answer every comment** in the thread: fix and push, or say why
   not. Blocking findings are fixed or argued down, never deferred.
   After any push, re-run the gates and ask the *same* agents to
   re-review; each one's latest summary is the one that counts.
5. **Merge** (merge commit) when all hold on the current head: every
   reviewer's latest summary says approved; every comment has an
   answer; the gates are green on that exact head, run after the last
   push; `main` has not moved since. If `main` moved, merge it in and
   return to 4.
6. **At the merge, comment on the PR** in plain words: what changed and
   what is worth reading afterwards. Always repeat a reviewer's
   `For Eric to read:` line when there is one.
7. **Delete the merged branch** on origin and locally and start the
   next change fresh from `main`. Never stack work on merged history;
   never delete a branch with unmerged commits or someone else's.

The reviewer is a second reader, not a substitute for the gates.

### Stop and ask, with the reason

- **A gate that cannot run where the session is** (generalized from
  strange-seas). A repo with a native or device target, such as an
  Android app or a Playdate build, has gates that need an emulator, a
  simulator or hardware. Its `CLAUDE.md` maps paths to gates. A PR
  touching a path whose gate cannot run here stays open, saying which
  gate is owed, for a machine that can run it. Never merge on "it would
  probably pass", and never describe the diff narrowly to dodge a gate.
- **A decision that is Eric's**: a product choice, a setup step only he
  can do, a change you judge too risky to ship unseen.
- **A PR Eric said to hold** is held.

### Forks: merge on Eric's fork only

Where a repo is a fork with an `upstream` that other people depend on
(gradebook: `ericeslinger/gradebook` is the fork, `stubgrub/gradebook`
the upstream), the loop above runs **on the fork and stops there**.
Never push to `upstream`, any ref, any form. Never open, comment on,
approve or merge a PR on `upstream`: those are Eric's, by hand, because
they affect other people. If asked to prepare one, push the branch to
the fork and give him the compare link.

## Working rules, whatever the stack

- **Don't invent a third way.** If the repo has a pattern for what you
  are adding, copy the nearest example.
- **A test that does not run is not a test.** Wire a new suite into a
  gate in the change that creates it. Never skip, disable or loosen a
  test to get green.
- **Say what is actually true.** A skipped check, a red suite, an
  unverified claim: say so plainly. Never report a gate you did not run
  as passing.
- **Commits and PR bodies** say what changed and why, with backlog ids
  where they exist. No model identifiers or tooling banners in commits,
  PR bodies or code comments.
- **Decisions are dated in place** and retired by an explicit dated
  edit, never silently contradicted.

## When you learn something here

A fix or practice discovered in one repo that would bite the others
(a reviewer blind spot, a cloud-container workaround, a sharper merge
rule) goes **here, by PR to `ericeslinger/claude-skills`**
(`/house-style:revise-conventions`), not into that repo's `CLAUDE.md`
and not hand-copied to its siblings. Every repo has it at its next
session. That repo is public: carry the convention, never a private
value.

## Where the rest is

If the `house-style` skills are not listed in this session, the plugin
is not installed; fetch what the task needs from
`https://raw.githubusercontent.com/ericeslinger/claude-skills/main/plugins/house-style/`:

- `agents/pr-review.md`, `agents/ui-review.md`: the reviewers' briefs.
- `skills/conventions/references/ui-design.md`: the UI rules.
- `skills/conventions/SKILL.md`: index of the stack conventions, and
  `skills/conventions/references/cloud-sessions.md` for what bites in
  Claude Code on the web.
- `skills/adopt/SKILL.md`: bringing a repo onto this file.
