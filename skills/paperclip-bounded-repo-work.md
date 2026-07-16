---
title: "Paperclip Bounded Repo Work"
type: "skill"
tags: ["paperclip", "agent-orchestration", "repo-operations", "verification-loop", "attention-budget"]
status: "draft"
applies_to: "all Paperclip tasks that touch a git repository (discovery, implementation, review)"
depends_on: []
promotes_from: "vend-go-matic-otel skill extraction, 2026-07 (placeholder — replace with house provenance convention if one exists)"
---

# Paperclip Bounded Repo Work

## Purpose

Standard operating policy for any Paperclip agent working against a checked-out
repo. This is the substrate skill — domain skills (e.g. `go-otel-migration`)
assume this is already in force and should not re-derive it.

The point is to stop paying orientation cost per-task for problems that are
actually solved once, globally: stale state, unbounded exploration, silent
scope creep, and unreviewable output.

## 1. Preflight (non-negotiable, first action)

Before reading or editing anything:

1. Check workspace state first, before running anything destructive:
    `git status --short --branch`
2. If the workspace is dirty:
    - If this is a known-ephemeral, Paperclip-only checkout with no
      possibility of unrelated user-owned work in it, proceeding to the
      reset sequence below is fine.
    - Otherwise — any doubt about whether the dirty state is disposable —
      **stop and report**. Do not silently preserve, merge, or overwrite
      untracked/uncommitted work based on a guess. Do not run the reset
      sequence below until this is resolved.
3. Once clear to proceed, run this exact command sequence (below).
4. **Hard gate:** the last two commands' output — `git rev-parse HEAD` and
    `git rev-parse origin/<base>` — must be identical. If they are not, do
    not branch off or start coding. Stop and report the mismatch instead;
    it means the reset didn't land the way it should have.
5. Record and report all three outputs (`git status --short --branch`,
    `git rev-parse HEAD`, `git rev-parse origin/<base>`) in every task
    report as proof of freshness — not just on failure.

Command sequence for step 3:

```
git fetch origin --prune
git checkout <base> || git checkout -b <base> --track origin/<base>
git reset --hard origin/<base>
git status --short --branch
git rev-parse HEAD
git rev-parse origin/<base>
```

If preflight cannot be completed (auth failure, missing remote, dirty
worktree that can't be safely resolved per step 2), **stop and report the
blocker**. Do not work around it silently.

## 2. Core assumption: stale workspace is the first hypothesis

When something looks wrong — a function that's "missing," a config that
"doesn't exist," a test that "should pass" — the first hypothesis is a stale
or mismatched workspace, not a wrong belief about the codebase. Re-verify
against the freshly-fetched base before concluding the code itself is the
problem.

## 3. Search/exploration bounds

- Form initial hypotheses before broad reading. Don't start with an unbounded
  repo crawl.
- Checkpoint every 5–10 files opened: what's been learned, what's still
  unverified, whether the current search direction is still justified.
- Avoid `vendor/`, generated code, and other low-signal directories unless a
  specific hypothesis requires looking there.
- If the search budget for the task is being exceeded without convergence,
  report that explicitly rather than continuing to browse.

## 4. Change discipline

- No auto-merge, ever. All output lands as a proposal for human review.
- Changes should be traceable to a stated hypothesis or acceptance criterion
  from the task prompt — no incidental refactors bundled in.
- If the task is discovery-only, no code changes and no PR, full stop —
  discovery output is a report, not a diff.

## 5. Stop conditions

Stop and report rather than improvising when:

- Expected files, functions, or entrypoints named in the task are absent
- The repo structure contradicts assumptions baked into the task prompt
- A required env/tool/credential is unavailable to complete verification
  (e.g. can't run `go test ./...` locally) — report this honestly rather than
  claiming untested work passed
- The task's scope would need to expand beyond what was asked to make
  progress — flag for scope confirmation instead of expanding silently

## 6. Final report requirements

Every task output includes:

- Base SHA / HEAD SHA / branch status (preflight proof)
- What was verified from code vs. inferred
- Files opened and search budget used, i.e. attention/cost telemetry — rough
  counts are acceptable, this is low-friction reporting, not instrumentation
  work
- Confidence level on the overall finding or change
- Explicit list of dead ends, if any, and why they were abandoned
- Recommendations for updating this skill or a domain skill, if the task
  surfaced a durable lesson

## Anti-patterns this skill guards against

- **Prompt roulette** — re-explaining the same operating policy per task
  instead of it being load-bearing infrastructure
- **Silent scope creep** — doing more than asked because it seemed adjacent
- **Confidence without verification** — reporting success without having run
  or checked anything

## Provenance / change log

- 2026-07: extracted from MrPaws (top-level agent) recommendation during
  OTEL migration skill-planning discussion. Split from `go-otel-migration`
  and `otel-discovery-policy` as the reusable substrate.
