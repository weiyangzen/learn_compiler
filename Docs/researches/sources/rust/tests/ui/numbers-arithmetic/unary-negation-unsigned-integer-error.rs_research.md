# Research: sources/rust/tests/ui/numbers-arithmetic/unary-negation-unsigned-integer-error.rs

## Purpose

`sources/rust/tests/ui/numbers-arithmetic/unary-negation-unsigned-integer-error.rs` is a Rust UI test source for numeric arithmetic semantics in the Rust UI suite, with emphasis on literal typing, overflow behavior, casts, shifts, float behavior, and runtime versus compile-time diagnostics. Its immediate focus is unary negation unsigned integer error, and the file functions as a diagnostic regression. Local comments identify this as: ! This test ensures that the unary negation operator (`-`) cannot be applied to unsigned ints.

## Important APIs and Data Structures

Declared APIs/data structures: fn `main`. Important concrete types visible in the source include `usize`, and `u32`. Important operations and APIs include `as` casts, and subtraction/negation.

## Control Flow

execution starts at `main`. declared items establish the types/functions under test: fn `main`. the main exercised operations are `as` casts, and subtraction/negation. compilation is expected to reach annotated diagnostics rather than a clean run.

## Dependencies

The file is self-contained apart from Rust `core`/`std` prelude items and the rustc UI test harness. The report intentionally does not rely on adjacent `.stderr`, `.fixed`, or unlisted auxiliary files; expected behavior is inferred from this source and its in-source annotations only.

## Integration Points

It integrates with rustc parsing, type checking, const evaluation, MIR building, overflow instrumentation, codegen assumptions, and the UI test harness for numeric regressions.

## Risks

Numeric tests are sensitive to debug assertions, target pointer width, rounding modes, feature gates, and exact diagnostic wording for overflow or invalid casts. Because the file encodes inline `//~` expectations, span movement or wording changes can be as significant as semantic changes.

## Test and Build Signals

No `//@` directives are present, so the default UI harness mode applies. Inline diagnostic expectations appear 3 time(s), with kinds/signals ERROR. Representative annotations: `ERROR: cannot apply unary operator '-'`, `ERROR: cannot apply unary operator '-'`, and `ERROR: cannot apply unary operator '-'`. A focused validation command would use the Rust UI test harness for this single path rather than running unrelated project tests.
