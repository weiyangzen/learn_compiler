# Research: sources/rust/tests/ui/match/match_non_exhaustive.rs

## Purpose
This UI test documents match expressions and pattern analysis for `match_non_exhaustive.rs`. The file-level comments identify the scenario as: The error message for non-exhaustive matches on non-local enums Ignore non_exhaustive in the same crate No error for enums defined in this crate. It belongs to the `match` slice of UI coverage and should be read as a regression test for the exact compiler phase behavior implied by the source and annotations.

## Important APIs/Data Structures
Declared symbols include functions: `foo`, `bar`, `main`; enums: `L`. Important syntactic data under test: 5 `match` expression(s), 5 match/pattern arm marker(s), 2 macro invocation(s).

## Control Flow
Execution or compilation reaches match scrutinees, arms, patterns, and guards; type checking, usefulness/exhaustiveness, and later MIR lowering validate the accepted control-flow shape. Entry points/functions present: `foo, bar, main`.

## Dependencies
Explicit imports/extern crates: `match_non_exhaustive_lib`, `match_non_exhaustive_lib::{E1, E2}`. Compiletest auxiliary directives connect it to helper crates: `aux-build:match_non_exhaustive_lib.rs`. Compiler subsystems involved: pattern typing, exhaustiveness, guards, borrow checking, range validation, and MIR lowering.

## Integration Points
Integrated through the Rust compiletest UI suite under `sources/rust/tests/ui/match`, where annotations and companion stderr/stdout files define the expected behavior. Harness directives in this file include `aux-build:match_non_exhaustive_lib.rs`.

## Risks
Diagnostic text, labels, and span placement are brittle because the test contains explicit `ERROR`/`WARN`/`HELP` expectations. Usefulness/exhaustiveness, pattern-typing, guard handling, or borrow-check changes can move the diagnostic to a different arm or phase.

## Test/Build Signals
Signals: 3 annotated diagnostic expectation(s). Source length is 33 line(s). Representative expected diagnostics mention: : non-exhaustive patterns: `L::B` not covered [E0004]; : non-exhaustive patterns: type `E1` is non-empty [E0004]; : non-exhaustive patterns: `_` not covered [E0004].
