# Research: sources/rust/tests/ui/feature-gates/incomplete-features.rs

## Purpose
This UI test covers feature-gate enforcement and unstable-language diagnostics for `incomplete-features`, usually by compiling a focused crate that should either pass under selected flags or emit stable gate diagnostics.

## Important APIs and Data Structures
functions: main; attributes: cfg_attr(warn, warn(incomplete_features)), cfg_attr(expect, expect(incomplete_features)), feature(test_incomplete_feature)

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/incomplete-features.rs`; revision matrix warn expect

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate

## Test and Build Signals
check-pass compile success is expected

Notable harness directives: // gate-test-test_incomplete_feature; //@ check-pass; //@ revisions: warn expect

Feature attributes under test or enabled for setup: test_incomplete_feature
