# Research: sources/rust/tests/ui/precondition-checks/cfg-ub-checks-yes.rs

## Purpose
This unsafe precondition checking UI test exercises runtime UB precondition instrumentation. It is a compiletest input whose source-level annotations define the expected compiler behavior for `sources/rust/tests/ui/precondition-checks/cfg-ub-checks-yes.rs`.

## Important APIs/Data Structures
- Local declarations: `function main`, `function compiles_differently`.
- Crate attributes/features: `#![feature(cfg_ub_checks)]`.

## Control Flow
- Execution or type-checking enters through `main`, with compiletest validating diagnostics around annotated statements.
- The body contains 3 macros, which are the main points where the compiler path under test is exercised.

## Dependencies
- Compiletest directives: //@ run-pass; //@ compile-flags: -Zub-checks=yes.

## Integration Points
- Connects to codegen/runtime UB-check insertion for unsafe standard-library preconditions and to compiletest revisions that distinguish enabled/disabled checking.

## Risks
- Because this is a unsafe precondition checking UI test, small compiler changes can regress it by changing diagnostic spans, wording, or whether an annotated case is accepted.
- Instrumentation changes risk missing a UB precondition, emitting checks in the wrong configuration, or producing unstable panic messages.

## Test/Build Signals
- Found 2 compiletest directive(s), including `//@ run-pass`.
- No inline `//~` diagnostics were found; pass/fail likely depends on successful compilation, run-pass behavior, or external `.stderr`/`.stdout` expectations.
- The test is expected to build and run successfully, so runtime behavior is part of the signal.
- Command-line flags in the source are part of the test contract and must be preserved when moving or refactoring it.
- Targeted validation command: `./x.py test sources/rust/tests/ui/precondition-checks/cfg-ub-checks-yes.rs` (or the corresponding UI-test shard in the Rust test harness).
