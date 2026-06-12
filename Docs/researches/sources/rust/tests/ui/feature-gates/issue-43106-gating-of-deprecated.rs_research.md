# Research: sources/rust/tests/ui/feature-gates/issue-43106-gating-of-deprecated.rs

## Purpose
This UI test covers feature-gate enforcement and unstable-language diagnostics for `issue-43106-gating-of-deprecated`, usually by compiling a focused crate that should either pass under selected flags or emit stable gate diagnostics.

## Important APIs and Data Structures
functions: main

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/issue-43106-gating-of-deprecated.rs`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate

## Test and Build Signals
check-pass compile success is expected

Notable harness directives: //@ check-pass
