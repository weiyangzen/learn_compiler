# Research: sources/rust/tests/ui/feature-gates/auxiliary/cfg-target-thread-local.rs

## Purpose
This UI test covers feature-gate enforcement and unstable-language diagnostics for `cfg-target-thread-local`, usually by compiling a focused crate that should either pass under selected flags or emit stable gate diagnostics.

## Important APIs and Data Structures
statics: FOO; attributes: feature(thread_local), feature(cfg_target_thread_local), no_mangle, cfg_attr(target_thread_local, thread_local)

## Control Flow
the test is declaration-driven; compiler parsing, name resolution, type checking, or feature checking is the main control path

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/auxiliary/cfg-target-thread-local.rs`; serves as an auxiliary crate for sibling tests rather than a primary diagnostic case

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; cfg and target filtering must stay aligned with supported platforms

## Test and Build Signals
standard rustc UI harness behavior applies; expected output is inferred from inline markers and companion stderr files when present

Feature attributes under test or enabled for setup: thread_local, cfg_target_thread_local
