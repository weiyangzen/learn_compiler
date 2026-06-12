# Research: sources/rust/tests/ui/numbers-arithmetic/shift-near-oflo.rs

## Purpose

`sources/rust/tests/ui/numbers-arithmetic/shift-near-oflo.rs` is a Rust UI test source for numeric arithmetic semantics in the Rust UI suite, with emphasis on literal typing, overflow behavior, casts, shifts, float behavior, and runtime versus compile-time diagnostics. Its immediate focus is shift semantics, and the file functions as a run-pass behavioral regression. Local comments identify this as: Check that we do *not* overflow on a number of edge cases. (compare with test/run-fail/overflowing-{lsh,rsh}*.rs) Work around constant-evaluation.

## Important APIs and Data Structures

Declared APIs/data structures: fn `main`, fn `id`, fn `test_left_shift`, fn `test_right_shift`, and macro `tests`. Important concrete types visible in the source include `u8`, `u16`, `u32`, `u64`, `i32`, `i8`, `i16`, and `i64`. Important operations and APIs include asserted equality, `as` casts, left shifts, right shifts, addition, and subtraction/negation. Attributes influence the API surface or harness behavior: `#![allow(static_mut_refs)]`, and `#[inline(never)]`.

## Control Flow

execution starts at `main`. declared items establish the types/functions under test: fn `main`, fn `id`, fn `test_left_shift`, fn `test_right_shift`, and macro `tests`. top-level constant/static state includes 0 const item(s) and 1 static item(s). the main exercised operations are asserted equality, `as` casts, left shifts, right shifts, addition, and subtraction/negation. the run-pass contract requires successful compilation and execution.

## Dependencies

Crate attributes/feature gates include `#![allow(static_mut_refs)]`, and `#[inline(never)]`. The report intentionally does not rely on adjacent `.stderr`, `.fixed`, or unlisted auxiliary files; expected behavior is inferred from this source and its in-source annotations only.

## Integration Points

It integrates with rustc parsing, type checking, const evaluation, MIR building, overflow instrumentation, codegen assumptions, and the UI test harness for numeric regressions. Compile flags in the source are part of the contract and may select debug assertions, feature gates, target cfgs, or diagnostic modes.

## Risks

Numeric tests are sensitive to debug assertions, target pointer width, rounding modes, feature gates, and exact diagnostic wording for overflow or invalid casts. For run-pass behavior, assertions can hide platform assumptions if literals, pointer widths, or layouts differ by target. Arithmetic edge cases may differ between debug and optimized modes, const evaluation and runtime paths, or signed and unsigned operands.

## Test and Build Signals

Source directives include `run-pass`, and `compile-flags: -C debug-assertions`. There are no inline `//~` diagnostic expectations; success, panic behavior, or build mode is controlled by the directives and assertions. Runtime or const assertions in the file are direct pass/fail signals when the harness runs the test binary. The compile flags are part of the build signal and should be retained in any reduced reproduction. A focused validation command would use the Rust UI test harness for this single path rather than running unrelated project tests.
