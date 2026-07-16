---
title: "Go OTEL Migration"
type: "skill"
tags: ["go", "opentelemetry", "datadog", "tracing", "vendor-migration"]
status: "draft"
applies_to: "migrating a Go service's tracing from Datadog to OpenTelemetry"
depends_on: ["paperclip-bounded-repo-work"]
promotes_from: "vend-go-matic-otel skill extraction, 2026-07 (placeholder — replace with house provenance convention if one exists)"
---

# Go OTEL Migration

## Purpose

Reusable doctrine for migrating a Go service's tracing instrumentation from
Datadog to OpenTelemetry. Assumes `paperclip-bounded-repo-work` is already in
force for checkout, search bounds, and reporting — this skill only adds
migration-domain rules on top.

The general pattern (preserve semantics, make vendor decisions explicit,
fail closed on missing config) is intended to generalize to other
vendor-migration skills later, not just this one.

## Core principles

1. **Preserve existing span semantics where possible.** Span names,
    attributes, and hierarchy carry operational meaning (dashboards, alerts).
    Don't silently rename or restructure spans as a side effect of swapping
    exporters.

2. **Datadog profiling / runtime metrics is a separate, explicit decision.**
    Tracing migration does not imply dropping Datadog APM profiling or
    runtime metrics. State explicitly whether profiling is in scope; default
    to leaving it alone unless the task says otherwise.

3. **Service/resource identity must be explicit and testable.** Service
    name, environment, version, and deployment region should be set as
    explicit OTEL resource attributes, not left to defaults or inferred
    implicitly. Where possible, these should be verifiable with a test rather
    than only asserted.

4. **Exporter behavior is region-gated, and gating must be explicit.** Don't
    assume a single global exporter config. Identify how the service
    determines region/environment (e.g. injected env var, config service) and
    make the exporter's behavior conditional on it, visibly. Default to an
    **exact allowlist match** (not a prefix or pattern match) unless the task
    explicitly calls for pattern-based gating — exact matching fails closed
    more predictably.

5. **Fail closed when region/config is missing or ambiguous.** If the
    service can't determine its region or exporter target, it should no-op
    rather than guess or default to an emitting state that could be wrong
    (e.g. shipping traces to the wrong region/backend).

6. **Graceful shutdown/flush is part of the migration, not an afterthought.**
    Tracer providers/exporters typically buffer spans and require an explicit
    `Shutdown(ctx)` (or equivalent) on service exit to flush pending spans.
    Verify this is wired into the service's actual shutdown path, not just
    present in an example/init function that nothing calls.

7. **Respect existing dependency/version constraints.** Inspect the repo's
    Go version and current dependency graph before assuming the latest OTEL
    SDK is a drop-in. Prefer OTEL package versions compatible with the
    existing toolchain. Do not let `go mod tidy` or similar force a Go
    toolchain upgrade as a side effect — that requires separate approval.

8. **Propagation must be checked in both directions, and compatibility must
    not be assumed.** Verify:
    - inbound: incoming request headers are parsed into a valid context
    - outbound: outgoing client calls attach W3C `traceparent`/`tracestate`
    - whether any Datadog-native propagation compatibility is still required
      during the migration window (i.e. don't assume every caller or
      downstream receiver is already W3C-only — mixed-mode traffic during a
      phased migration is common and should be confirmed, not assumed away)

9. **Async/Kafka propagation is out of scope unless explicitly scoped.**
    Message-queue trace propagation is a materially different problem
    (no synchronous header round-trip) and should not be silently bundled
    into an HTTP-focused migration task. If discovered during work, report it
    as a follow-up rather than implementing it inline.

## Validation expectations

- Focused tracing-init tests (not a full suite run as a substitute)
- Region-gate tests: confirm no-op behavior when region/config is absent,
  and confirm exact-match (not prefix/pattern) behavior unless the task
  specified otherwise
- Shutdown/flush test or manual verification that `Shutdown(ctx)` is wired
  into the actual service exit path
- `go test ./...` — and if it can't be run (env constraints), report that
  honestly rather than asserting it passed
- Report any test flakiness encountered as a repo-local note, not a global
  finding, unless it recurs across repos

## Anti-patterns this skill guards against

- Treating an OTEL migration as "just swap the exporter" and losing span
  semantics or profiling coverage as collateral damage
- Emitting traces from a service that can't confirm its own region
- Quietly expanding an HTTP tracing migration into async/Kafka propagation
  work without scope confirmation

## Reporting requirements

In addition to the base reporting from `paperclip-bounded-repo-work`,
include:

- Which of the 9 core principles above were verified vs. not applicable for
  this service
- Explicit statement of profiling-in-scope / profiling-out-of-scope
- Explicit statement of region-gate matching mode used (exact vs
  prefix/pattern) and why, if not the exact-match default
- Explicit statement of whether Datadog propagation compatibility is
  required during the migration window
- Confirmation that shutdown/flush is wired into the real exit path, not
  just present in init code
- Explicit statement of whether async/Kafka propagation was found and
  deferred

## Provenance / change log

- 2026-07: extracted from MrPaws (top-level agent) recommendation during
  vend-go-matic OTEL migration skill-planning discussion.
