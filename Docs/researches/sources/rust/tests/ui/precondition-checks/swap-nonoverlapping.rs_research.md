# Research: sources/rust/tests/ui/precondition-checks/swap-nonoverlapping.rs

## Purpose
This unsafe precondition checking UI test exercises Pin, Unpin, or pinned-drop behavior, runtime UB precondition instrumentation. It is a compiletest input whose source-level annotations define the expected compiler behavior for `sources/rust/tests/ui/precondition-checks/swap-nonoverlapping.rs`.

## Important APIs/Data Structures
- Local declarations: `function main`.
- Imports/external crates: `use std::ptr;`.
- Crate attributes/features: `#![allow(invalid_null_arguments)]`.

## Control Flow
- Execution or type-checking enters through `main`, with compiletest validating diagnostics around annotated statements.
- The body contains 2 unsafe blocks/calls, which are the main points where the compiler path under test is exercised.

## Dependencies
- Compiletest directives: //@ run-crash; //@ compile-flags: -Copt-level=3 -Cdebug-assertions=no -Zub-checks=yes; //@ error-pattern: unsafe precondition(s) violated: ptr::swap_nonoverlapping requires; //@ revisions: null_src null_dst misaligned_src misaligned_dst overlapping.
- Rust dependencies are declared in-source through `use std::ptr;`.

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
- Targeted validation command: `./x.py test sources/rust/tests/ui/precondition-checks/swap-nonoverlapping.rs` (or the corresponding UI-test shard in the Rust test harness).
