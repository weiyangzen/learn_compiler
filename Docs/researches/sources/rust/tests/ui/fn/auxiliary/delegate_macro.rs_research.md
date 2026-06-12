# Research: sources/rust/tests/ui/fn/auxiliary/delegate_macro.rs

## Purpose
This UI test targets function signature, function item, function pointer, or call diagnostics in `delegate_macro`, using a small Rust crate to pin the intended compiler behavior.

## Important APIs and Data Structures
macros: delegate

## Control Flow
the test is declaration-driven; compiler parsing, name resolution, type checking, or feature checking is the main control path; macro expansion is part of the exercised flow

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/fn/auxiliary/delegate_macro.rs`; serves as an auxiliary crate for sibling tests rather than a primary diagnostic case

## Risks
main risk is accidental broadening or weakening of the regression assertion during edits

## Test and Build Signals
standard rustc UI harness behavior applies; expected output is inferred from inline markers and companion stderr files when present
