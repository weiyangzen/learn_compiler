# Research: sources/rust/tests/ui/numbers-arithmetic/float-int-invalid-const-cast.rs

## Purpose

`sources/rust/tests/ui/numbers-arithmetic/float-int-invalid-const-cast.rs` is a Rust UI test source for numeric arithmetic semantics in the Rust UI suite, with emphasis on literal typing, overflow behavior, casts, shifts, float behavior, and runtime versus compile-time diagnostics. Its immediate focus is floating-point semantics, and numeric cast checking, and the file functions as a run-pass behavioral regression. Local comments identify this as: Forces evaluation of constants, triggering hard error.

## Important APIs and Data Structures

Declared APIs/data structures: fn `force`, and fn `main`. Important concrete types visible in the source include `u16`, `u128`, `u64`, `u32`, `u8`, `i8`, `i32`, `i128`, `i64`, `f32`, and `f64`. Important operations and APIs include `as` casts, and subtraction/negation.

## Control Flow

execution starts at `main`. declared items establish the types/functions under test: fn `force`, and fn `main`. the main exercised operations are `as` casts, and subtraction/negation. the run-pass contract requires successful compilation and execution.

## Dependencies

The file is self-contained apart from Rust `core`/`std` prelude items and the rustc UI test harness. The report intentionally does not rely on adjacent `.stderr`, `.fixed`, or unlisted auxiliary files; expected behavior is inferred from this source and its in-source annotations only.

## Integration Points

It integrates with rustc parsing, type checking, const evaluation, MIR building, overflow instrumentation, codegen assumptions, and the UI test harness for numeric regressions.

## Risks

Numeric tests are sensitive to debug assertions, target pointer width, rounding modes, feature gates, and exact diagnostic wording for overflow or invalid casts. For run-pass behavior, assertions can hide platform assumptions if literals, pointer widths, or layouts differ by target. Floating-point expectations are vulnerable to rounding, NaN payload/sign behavior, feature availability, and backend lowering differences.

## Test and Build Signals

Source directives include `run-pass`. There are no inline `//~` diagnostic expectations; success, panic behavior, or build mode is controlled by the directives and assertions. A focused validation command would use the Rust UI test harness for this single path rather than running unrelated project tests.
