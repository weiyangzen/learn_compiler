# Research: sources/rust/tests/ui/numbers-arithmetic/float_math.rs

## Purpose

`sources/rust/tests/ui/numbers-arithmetic/float_math.rs` is a Rust UI test source for numeric arithmetic semantics in the Rust UI suite, with emphasis on literal typing, overflow behavior, casts, shifts, float behavior, and runtime versus compile-time diagnostics. Its immediate focus is floating-point semantics, and the file functions as a run-pass behavioral regression. Local comments identify this as: make sure they all map to the correct operation.

## Important APIs and Data Structures

Declared APIs/data structures: fn `test_operations`, and fn `main`. Important concrete types visible in the source include `f64`. Important operations and APIs include asserted equality, division, remainder, addition, subtraction/negation, and multiplication/deref. Attributes influence the API surface or harness behavior: `#![feature(core_intrinsics)]`, and `#[inline(never)]`.

## Control Flow

execution starts at `main`. declared items establish the types/functions under test: fn `test_operations`, and fn `main`. the main exercised operations are asserted equality, division, remainder, addition, subtraction/negation, and multiplication/deref. the run-pass contract requires successful compilation and execution.

## Dependencies

Explicit imports/crates are `use std::intrinsics::{fadd_fast, fsub_fast, fmul_fast, fdiv_fast, frem_fast}`. Crate attributes/feature gates include `#![feature(core_intrinsics)]`, and `#[inline(never)]`. The report intentionally does not rely on adjacent `.stderr`, `.fixed`, or unlisted auxiliary files; expected behavior is inferred from this source and its in-source annotations only.

## Integration Points

It integrates with rustc parsing, type checking, const evaluation, MIR building, overflow instrumentation, codegen assumptions, and the UI test harness for numeric regressions.

## Risks

Numeric tests are sensitive to debug assertions, target pointer width, rounding modes, feature gates, and exact diagnostic wording for overflow or invalid casts. For run-pass behavior, assertions can hide platform assumptions if literals, pointer widths, or layouts differ by target. Floating-point expectations are vulnerable to rounding, NaN payload/sign behavior, feature availability, and backend lowering differences.

## Test and Build Signals

Source directives include `run-pass`. There are no inline `//~` diagnostic expectations; success, panic behavior, or build mode is controlled by the directives and assertions. Runtime or const assertions in the file are direct pass/fail signals when the harness runs the test binary. A focused validation command would use the Rust UI test harness for this single path rather than running unrelated project tests.
