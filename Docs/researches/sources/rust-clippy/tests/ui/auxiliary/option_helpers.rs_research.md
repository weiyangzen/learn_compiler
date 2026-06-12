# Research: sources/rust-clippy/tests/ui/auxiliary/option_helpers.rs

## Purpose
auxiliary crate used by neighboring UI tests to supply external items, macros, or proc-macro surfaces; directly names Clippy lints such as `return_self_not_must_use`.

## Important APIs/Data Structures
functions: `filter`, `next`, `next_back`, `find`, `position`, `rposition`, `nth`, `skip`, `skip_while`, and `count`; structs: `IteratorFalsePositives`, and `IteratorMethodFalsePositives`; macro invocations/definitions: `macro_rules!`, and `unimplemented!`; crate/item attributes include `allow(dead_code, unused_variables, clippy::return_self_not_must_use)`, `macro_export`, and `derive(Copy, Clone)`.

## Control Flow
helper functions provide alternate lint contexts, generic signatures, trait methods, or suppression cases; macro definitions or expansions create syntax that the lint must inspect after expansion; branching and loop constructs are intentionally shaped to expose the lint edge cases.

## Dependencies
depends mainly on the Rust standard library and the compile-test harness.

## Integration Points
compiled as an auxiliary crate and consumed through `//@ aux-build` or extern-crate linkage by test crates.

## Risks
renaming or reclassifying the referenced lint names would require fixture and expected-output updates; public API changes here can silently break dependent UI tests that import the auxiliary crate; small syntax edits may intentionally affect exact diagnostic spans and suggestion applicability.

## Test/Build Signals
crate-level lint attributes configure which Clippy or rustc diagnostics should be active; passing behavior is checked by the regular Clippy UI compile-test harness and expected output files; source size is 1464 bytes across 68 lines.
