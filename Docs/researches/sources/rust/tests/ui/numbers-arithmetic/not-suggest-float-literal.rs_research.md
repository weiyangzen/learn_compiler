# Research: sources/rust/tests/ui/numbers-arithmetic/not-suggest-float-literal.rs

## Purpose

`sources/rust/tests/ui/numbers-arithmetic/not-suggest-float-literal.rs` is a Rust UI test source for numeric arithmetic semantics in the Rust UI suite, with emphasis on literal typing, overflow behavior, casts, shifts, float behavior, and runtime versus compile-time diagnostics. Its immediate focus is floating-point semantics, and literal parsing/inference, and the file functions as a diagnostic regression.

## Important APIs and Data Structures

Declared APIs/data structures: fn `add_float_to_integer`, fn `add_str_to_float`, fn `add_lvar_to_float`, fn `subtract_float_from_integer`, fn `subtract_str_from_f64`, fn `subtract_lvar_from_f64`, fn `multiply_integer_by_float`, fn `multiply_f64_by_str`, fn `multiply_f64_by_lvar`, fn `divide_integer_by_float`, fn `divide_f64_by_str`, and fn `divide_f64_by_lvar`. Important concrete types visible in the source include `u8`, `f32`, and `f64`. Important operations and APIs include division, addition, subtraction/negation, and multiplication/deref.

## Control Flow

execution starts at `main`. declared items establish the types/functions under test: fn `add_float_to_integer`, fn `add_str_to_float`, fn `add_lvar_to_float`, fn `subtract_float_from_integer`, fn `subtract_str_from_f64`, fn `subtract_lvar_from_f64`, fn `multiply_integer_by_float`, and fn `multiply_f64_by_str`. the main exercised operations are division, addition, subtraction/negation, and multiplication/deref. compilation is expected to reach annotated diagnostics rather than a clean run.

## Dependencies

The file is self-contained apart from Rust `core`/`std` prelude items and the rustc UI test harness. The report intentionally does not rely on adjacent `.stderr`, `.fixed`, or unlisted auxiliary files; expected behavior is inferred from this source and its in-source annotations only.

## Integration Points

It integrates with rustc parsing, type checking, const evaluation, MIR building, overflow instrumentation, codegen assumptions, and the UI test harness for numeric regressions.

## Risks

Numeric tests are sensitive to debug assertions, target pointer width, rounding modes, feature gates, and exact diagnostic wording for overflow or invalid casts. Because the file encodes inline `//~` expectations, span movement or wording changes can be as significant as semantic changes. Floating-point expectations are vulnerable to rounding, NaN payload/sign behavior, feature availability, and backend lowering differences.

## Test and Build Signals

No `//@` directives are present, so the default UI harness mode applies. Inline diagnostic expectations appear 12 time(s), with kinds/signals ERROR. Representative annotations: `ERROR cannot add '{float}' to 'u8'`, `ERROR cannot add '&str' to 'f64'`, `ERROR cannot add '{integer}' to 'f64'`, and `ERROR cannot subtract '{float}' from 'u8'`. A focused validation command would use the Rust UI test harness for this single path rather than running unrelated project tests.
