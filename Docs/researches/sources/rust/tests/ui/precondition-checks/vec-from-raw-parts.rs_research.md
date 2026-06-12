# Research: sources/rust/tests/ui/precondition-checks/vec-from-raw-parts.rs

## Purpose
This unsafe precondition checking UI test exercises runtime UB precondition instrumentation. It is a compiletest input whose source-level annotations define the expected compiler behavior for `sources/rust/tests/ui/precondition-checks/vec-from-raw-parts.rs`.

## Important APIs/Data Structures
- Local declarations: `function main`.
- Crate attributes/features: `#![feature(allocator_api)]`.
- Unsafe/precondition API focus: `vec_from_raw_parts`, `string_from_raw_parts`.

## Control Flow
- Execution or type-checking enters through `main`, with compiletest validating diagnostics around annotated statements.
- The body contains 4 unsafe blocks/calls, which are the main points where the compiler path under test is exercised.

## Dependencies
- Compiletest directives: //@ run-crash; //@ compile-flags: -Cdebug-assertions=yes; //@ error-pattern: unsafe precondition(s) violated: Vec::from_raw_parts_in requires that length <= capacity; //@ revisions: vec_from_raw_parts vec_from_raw_parts_in string_from_raw_parts.

## Integration Points
- Connects to codegen/runtime UB-check insertion for unsafe standard-library preconditions and to compiletest revisions that distinguish enabled/disabled checking.
- Revision directives mean the same source is compiled under multiple configurations, so report expectations may be revision-specific.

## Risks
- Because this is a unsafe precondition checking UI test, small compiler changes can regress it by changing diagnostic spans, wording, or whether an annotated case is accepted.
- Instrumentation changes risk missing a UB precondition, emitting checks in the wrong configuration, or producing unstable panic messages.

## Test/Build Signals
- Found 4 compiletest directive(s), including `//@ run-crash`.
- No inline `//~` diagnostics were found; pass/fail likely depends on successful compilation, run-pass behavior, or external `.stderr`/`.stdout` expectations.
- Command-line flags in the source are part of the test contract and must be preserved when moving or refactoring it.
- Targeted validation command: `./x.py test sources/rust/tests/ui/precondition-checks/vec-from-raw-parts.rs` (or the corresponding UI-test shard in the Rust test harness).
