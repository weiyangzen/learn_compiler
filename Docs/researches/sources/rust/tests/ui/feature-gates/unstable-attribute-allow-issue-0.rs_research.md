# Research: sources/rust/tests/ui/feature-gates/unstable-attribute-allow-issue-0.rs

## Purpose
This UI test covers feature-gate enforcement and unstable-language diagnostics for `unstable-attribute-allow-issue-0`, usually by compiling a focused crate that should either pass under selected flags or emit stable gate diagnostics.

## Important APIs and Data Structures
functions: unstable_issue_0, unstable_issue_none, unstable_issue_not_allowed; attributes: feature(staged_api)

## Control Flow
top-level functions provide isolated compile-time fixtures rather than a complex runtime path; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/unstable-attribute-allow-issue-0.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/unstable-attribute-allow-issue-0.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
expected diagnostics are encoded inline (2 diagnostic marker(s))

Feature attributes under test or enabled for setup: staged_api

Representative diagnostic markers: //~^ ERROR `issue` must be a non-zero numeric string or "none"
