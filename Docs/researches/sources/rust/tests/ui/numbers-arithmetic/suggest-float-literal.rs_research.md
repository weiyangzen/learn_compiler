# Research: sources/rust/tests/ui/numbers-arithmetic/suggest-float-literal.rs

## Purpose

`sources/rust/tests/ui/numbers-arithmetic/suggest-float-literal.rs` is a Rust UI test source for numeric arithmetic semantics in the Rust UI suite, with emphasis on literal typing, overflow behavior, casts, shifts, float behavior, and runtime versus compile-time diagnostics. Its immediate focus is floating-point semantics, and literal parsing/inference, and the file functions as a diagnostic regression.

## Important APIs and Data Structures

Declared APIs/data structures: fn `add_integer_to_f32`, fn `add_integer_to_f64`, fn `subtract_integer_from_f32`, fn `subtract_integer_from_f64`, fn `multiply_f32_by_integer`, fn `multiply_f64_by_integer`, fn `divide_f32_by_integer`, fn `divide_f64_by_integer`, and fn `main`. Important concrete types visible in the source include `f32`, and `f64`. Important operations and APIs include division, addition, subtraction/negation, and multiplication/deref. Attributes influence the API surface or harness behavior: `#![allow(dead_code)]`.

## Control Flow

execution starts at `main`. declared items establish the types/functions under test: fn `add_integer_to_f32`, fn `add_integer_to_f64`, fn `subtract_integer_from_f32`, fn `subtract_integer_from_f64`, fn `multiply_f32_by_integer`, fn `multiply_f64_by_integer`, fn `divide_f32_by_integer`, and fn `divide_f64_by_integer`. the main exercised operations are division, addition, subtraction/negation, and multiplication/deref. compilation is expected to reach annotated diagnostics rather than a clean run.

## Dependencies

Crate attributes/feature gates include `#![allow(dead_code)]`. The report intentionally does not rely on adjacent `.stderr`, `.fixed`, or unlisted auxiliary files; expected behavior is inferred from this source and its in-source annotations only.

## Integration Points

It integrates with rustc parsing, type checking, const evaluation, MIR building, overflow instrumentation, codegen assumptions, and the UI test harness for numeric regressions.

## Risks

Numeric tests are sensitive to debug assertions, target pointer width, rounding modes, feature gates, and exact diagnostic wording for overflow or invalid casts. Because the file encodes inline `//~` expectations, span movement or wording changes can be as significant as semantic changes. Floating-point expectations are vulnerable to rounding, NaN payload/sign behavior, feature availability, and backend lowering differences.

## Test and Build Signals

Source directives include `run-rustfix`. Inline diagnostic expectations appear 8 time(s), with kinds/signals ERROR. Representative annotations: `ERROR cannot add '{integer}' to 'f32'`, `ERROR cannot add '{integer}' to 'f64'`, `ERROR cannot subtract '{integer}' from 'f32'`, and `ERROR cannot subtract '{integer}' from 'f64'`. A focused validation command would use the Rust UI test harness for this single path rather than running unrelated project tests.
