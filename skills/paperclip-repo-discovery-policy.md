---
title: "Paperclip Repo Discovery Policy"
type: "skill"
tags: ["paperclip", "discovery", "search-budget", "attention-routing", "orchestration", "otel"]
status: "active"
applies_to: "discovery-only repo archaeology tasks where the agent must decide where to look before a specific implementation path is known"
depends_on: ["paperclip-bounded-repo-work"]
related_docs: ["patterns/verification-loop.md", "principles/evidence-over-confidence.md"]
promotes_from: "vend-go-matic-otel skill extraction, 2026-07 (placeholder — replace with house provenance convention if one exists)"
---

# Paperclip Repo Discovery Policy

## Purpose

Policy for *where to look and when to stop looking* during open-ended,
discovery-only repo exploration — before there's a specific claim to verify.
This is the search-budget/attention-routing layer that sits upstream of
verification, not a restatement of it.

## Relationship to existing CAE docs (read this before extracting anything
else from this skill)

This skill was drafted after diffing its candidate content against
`patterns/verification-loop.md` and `principles/evidence-over-confidence.md`.
Findings:

- **Not duplicated:** neither existing doc covers routing attention across
  an unfamiliar codebase before a claim exists to check. Verification-loop's
  claim → check → update → stop-test cycle assumes a claim is already in
  hand; this skill is about producing that claim efficiently in the first
  place.
- **Partial overlap, intentionally not repeated here:** verification-loop's
  "claim, not question" guidance is the same instinct as this skill's
  "initial hypotheses before broad search" rule, applied one level up (to
  search direction rather than a single check). Don't restate the
  falsifiability argument here — see `patterns/verification-loop.md`
  directly.
- **Genuinely new, and the reason this is its own skill rather than a patch:**
  information-value gates, checkpoint cadence, compression/attention
  reporting as a first-class report artifact, and policy adaptation
  (promoting durable findings into skills). None of these exist in either
  source doc.

If future revisions of `verification-loop.md` or `evidence-over-confidence.md`
add search-routing content, patch there and trim this skill rather than
letting the two drift into overlapping doctrine.

## Core policy

### 1. Initial hypotheses before broad search

Before opening files beyond the entrypoint(s) named in the task, state 1-3
specific hypotheses about what the discovery will find (e.g. "tracing init
likely lives in `main.go` or a `telemetry/` package; region source is
probably an injected env var given how other services in this org are
configured"). Search is then directed at confirming or ruling out these
hypotheses, not at open-ended reading.

If no hypothesis can be stated yet, that's a signal to read just enough
(entrypoint, README, go.mod) to form one — not license for unbounded
browsing.

### 2. Information-value gates

Before opening each additional file (or small batch of related files), ask:
what specific hypothesis does this resolve, and is there a lower-cost way to
resolve it (grep/search first, full read second)? Opening a file "to see
what's there" without a hypothesis attached is the failure mode this gate
exists to catch.

Stop reading in a given direction once the marginal file stops changing the
answer to an open hypothesis — diminishing information value is a stop
signal, not a reason to read one more file to be sure.

### 3. Checkpoint cadence

Every 5-10 files opened, checkpoint explicitly:

- What's been learned (verified-from-code, not inferred)
- What hypotheses are now confirmed, ruled out, or still open
- Whether the current search direction is still justified by an open
  hypothesis, or has drifted into general exploration
- Remaining search budget for this task

A checkpoint that just says "still looking" without updating the hypothesis
list is not a checkpoint — it's a page count.

### 4. Compression / attention reporting

Discovery output should compress what was learned, not narrate the search
in file-open order. The report leads with findings organized by hypothesis
(confirmed / ruled out / still open), not with a chronological log of files
opened. File-open order and count belong in the attention/cost telemetry
section (see `paperclip-bounded-repo-work.md`), not the findings themselves.

### 5. Policy adaptation

Every discovery task ends with an explicit recommendation: does anything
found here belong in an existing skill (durable, cross-repo), a repo-local
context note (specific to this one repo), or neither (task-specific, not
worth persisting)? This is the mechanism by which discovery tasks feed back
into the skill library instead of each one starting cold.

Default to under-promoting: a finding observed once is a repo-local note,
not a skill update, until it recurs.

## Reporting requirements

In addition to the base reporting from `paperclip-bounded-repo-work`:

- Initial hypotheses stated, and their resolution (confirmed/ruled
  out/still open) at task end
- Checkpoint summaries (or at minimum, the final rollup if intermediate
  checkpoints weren't separately logged)
- Explicit promotion recommendation per the policy-adaptation section above

## Anti-patterns this skill guards against

- Unbounded repo crawling with no hypothesis to justify the direction
- Discovery reports structured as a chronological narrative of files opened
  rather than a compressed summary of findings
- Durable findings getting lost because no task ever asked "should this
  become a skill update"

## Provenance / change log

- 2026-07: extracted from MrPaws (top-level agent) recommendation during
  vend-go-matic OTEL migration skill-planning discussion. Drafted only after
  diffing against `patterns/verification-loop.md` and
  `principles/evidence-over-confidence.md` confirmed the search-budget/
  attention-routing content was distinct rather than duplicative.
