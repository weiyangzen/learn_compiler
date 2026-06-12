# Research: sources/rust/tests/ui/numbers-arithmetic/overflowing-neg-nonzero.rs

## Purpose

`sources/rust/tests/ui/numbers-arithmetic/overflowing-neg-nonzero.rs` is a Rust UI test source for numeric arithmetic semantics in the Rust UI suite, with emphasis on literal typing, overflow behavior, casts, shifts, float behavior, and runtime versus compile-time diagnostics. Its immediate focus is overflow behavior, and the file functions as a behavioral regression.

## Important APIs and Data Structures

Declared APIs/data structures: fn `main`. Important concrete types visible in the source include `i8`, and `NonZero`. Important operations and APIs include subtraction/negation. Attributes influence the API surface or harness behavior: `#![allow(arithmetic_overflow)]`.

## Control Flow

execution starts at `main`. declared items establish the types/functions under test: fn `main`. the main exercised operations are subtraction/negation.

## Dependencies

Explicit imports/crates are `use std::num::NonZero`. Crate attributes/feature gates include `#![allow(arithmetic_overflow)]`. The report intentionally does not rely on adjacent `.stderr`, `.fixed`, or unlisted auxiliary files; expected behavior is inferred from this source and its in-source annotations only.

## Integration Points

It integrates with rustc parsing, type checking, const evaluation, MIR building, overflow instrumentation, codegen assumptions, and the UI test harness for numeric regressions. Compile flags in the source are part of the contract and may select debug assertions, feature gates, target cfgs, or diagnostic modes.

## Risks

Numeric tests are sensitive to debug assertions, target pointer width, rounding modes, feature gates, and exact diagnostic wording for overflow or invalid casts. Target filters or ignore directives should be preserved unless the underlying platform constraint has been revalidated. Arithmetic edge cases may differ between debug and optimized modes, const evaluation and runtime paths, or signed and unsigned operands.

## Test and Build Signals

Source directives include `run-fail`, `error-pattern:attempt to negate with overflow`, `needs-subprocess`, and `compile-flags: -C debug-assertions`. There are no inline `//~` diagnostic expectations; success, panic behavior, or build mode is controlled by the directives and assertions. The compile flags are part of the build signal and should be retained in any reduced reproduction. A focused validation command would use the Rust UI test harness for this single path rather than running unrelated project tests.
