# Research: sources/rust/tests/ui/numbers-arithmetic/f32-literal-rounding-32805.rs

## Purpose

`sources/rust/tests/ui/numbers-arithmetic/f32-literal-rounding-32805.rs` is a Rust UI test source for numeric arithmetic semantics in the Rust UI suite, with emphasis on literal typing, overflow behavior, casts, shifts, float behavior, and runtime versus compile-time diagnostics. Its immediate focus is literal parsing/inference, and the file functions as a run-pass behavioral regression. Local comments identify this as: https://github.com/rust-lang/rust/issues/32805.

## Important APIs and Data Structures

Declared APIs/data structures: fn `const_mir`, and fn `main`. Important concrete types visible in the source include `f32`. Important operations and APIs include asserted equality, and subtraction/negation.

## Control Flow

execution starts at `main`. declared items establish the types/functions under test: fn `const_mir`, and fn `main`. the main exercised operations are asserted equality, and subtraction/negation. the run-pass contract requires successful compilation and execution.

## Dependencies

The file is self-contained apart from Rust `core`/`std` prelude items and the rustc UI test harness. The report intentionally does not rely on adjacent `.stderr`, `.fixed`, or unlisted auxiliary files; expected behavior is inferred from this source and its in-source annotations only.

## Integration Points

It integrates with rustc parsing, type checking, const evaluation, MIR building, overflow instrumentation, codegen assumptions, and the UI test harness for numeric regressions.

## Risks

Numeric tests are sensitive to debug assertions, target pointer width, rounding modes, feature gates, and exact diagnostic wording for overflow or invalid casts. For run-pass behavior, assertions can hide platform assumptions if literals, pointer widths, or layouts differ by target.

## Test and Build Signals

Source directives include `run-pass`. There are no inline `//~` diagnostic expectations; success, panic behavior, or build mode is controlled by the directives and assertions. Runtime or const assertions in the file are direct pass/fail signals when the harness runs the test binary. A focused validation command would use the Rust UI test harness for this single path rather than running unrelated project tests.
