# Research: sources/rust/tests/ui/feature-gates/test-listing-format-json.rs

## Purpose
This UI test covers feature-gate enforcement and unstable-language diagnostics for `test-listing-format-json`, usually by compiling a focused crate that should either pass under selected flags or emit stable gate diagnostics.

## Important APIs and Data Structures
functions: m_test, z_test, a_test; attributes: cfg(test), test

## Control Flow
top-level functions provide isolated compile-time fixtures rather than a complex runtime path

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/test-listing-format-json.rs`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; cfg and target filtering must stay aligned with supported platforms

## Test and Build Signals
compile flags: --test; target/test filters: //@ ignore-nightly

Notable harness directives: //@ no-prefer-dynamic; //@ compile-flags: --test; //@ run-flags: --list --format json -Zunstable-options; //@ run-fail; //@ check-run-results; //@ ignore-nightly; //@ unset-exec-env:RUSTC_BOOTSTRAP
