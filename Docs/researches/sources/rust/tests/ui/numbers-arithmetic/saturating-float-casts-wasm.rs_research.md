# Research: sources/rust/tests/ui/numbers-arithmetic/saturating-float-casts-wasm.rs

## Purpose

`sources/rust/tests/ui/numbers-arithmetic/saturating-float-casts-wasm.rs` is a Rust UI test source for numeric arithmetic semantics in the Rust UI suite, with emphasis on literal typing, overflow behavior, casts, shifts, float behavior, and runtime versus compile-time diagnostics. Its immediate focus is floating-point semantics, and numeric cast checking, and the file functions as a run-pass behavioral regression.

## Important APIs and Data Structures

Declared APIs/data structures: fn `main`. Important operations and APIs include overflowing arithmetic APIs. Attributes influence the API surface or harness behavior: `#![feature(test, stmt_expr_attributes)]`, `#![deny(overflowing_literals)]`, and `#[path = "saturating-float-casts-impl.rs"]`.

## Control Flow

execution starts at `main`. declared items establish the types/functions under test: fn `main`. the main exercised operations are overflowing arithmetic APIs. the run-pass contract requires successful compilation and execution.

## Dependencies

Crate attributes/feature gates include `#![feature(test, stmt_expr_attributes)]`, `#![deny(overflowing_literals)]`, and `#[path = "saturating-float-casts-impl.rs"]`. The report intentionally does not rely on adjacent `.stderr`, `.fixed`, or unlisted auxiliary files; expected behavior is inferred from this source and its in-source annotations only.

## Integration Points

It integrates with rustc parsing, type checking, const evaluation, MIR building, overflow instrumentation, codegen assumptions, and the UI test harness for numeric regressions. Compile flags in the source are part of the contract and may select debug assertions, feature gates, target cfgs, or diagnostic modes.

## Risks

Numeric tests are sensitive to debug assertions, target pointer width, rounding modes, feature gates, and exact diagnostic wording for overflow or invalid casts. For run-pass behavior, assertions can hide platform assumptions if literals, pointer widths, or layouts differ by target. Target filters or ignore directives should be preserved unless the underlying platform constraint has been revalidated. Floating-point expectations are vulnerable to rounding, NaN payload/sign behavior, feature availability, and backend lowering differences.

## Test and Build Signals

Source directives include `run-pass`, `only-wasm32`, and `compile-flags: -Zmir-opt-level=0 -C target-feature=+nontrapping-fptoint`. There are no inline `//~` diagnostic expectations; success, panic behavior, or build mode is controlled by the directives and assertions. The compile flags are part of the build signal and should be retained in any reduced reproduction. A focused validation command would use the Rust UI test harness for this single path rather than running unrelated project tests.
