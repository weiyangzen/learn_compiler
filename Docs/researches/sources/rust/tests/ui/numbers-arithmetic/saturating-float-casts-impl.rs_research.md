# Research: sources/rust/tests/ui/numbers-arithmetic/saturating-float-casts-impl.rs

## Purpose

`sources/rust/tests/ui/numbers-arithmetic/saturating-float-casts-impl.rs` is a Rust UI test source for numeric arithmetic semantics in the Rust UI suite, with emphasis on literal typing, overflow behavior, casts, shifts, float behavior, and runtime versus compile-time diagnostics. Its immediate focus is floating-point semantics, and numeric cast checking, and the file functions as a behavioral regression. Local comments identify this as: Tests saturating float->int casts. See u128-as-f32.rs for the opposite direction. Some of these tests come from a similar file in miri, tests/run-pass/float.rs. Individual test cases are potentially duplicated.

## Important APIs and Data Structures

Declared APIs/data structures: fn `assert_eq`, trait `FloatToInt`, fn `cast`, fn `cast_unchecked`, fn `test_both_cast`, fn `casts`, fn `run`, macro `test`, macro `common_fptoi_tests`, macro `fptoui_tests`, and 12 impl blocks. Important concrete types visible in the source include `u128`, `u32`, `u64`, `u8`, `u16`, `i8`, `i32`, `i64`, `i128`, `i16`, `f32`, and `f64`. Important operations and APIs include asserted equality, overflowing arithmetic APIs, wrapping arithmetic APIs, `for` loops, `as` casts, division, addition, subtraction/negation, and multiplication/deref. Attributes influence the API surface or harness behavior: `#[track_caller]`, `#[inline(never)]`, and `#[cfg(not(target_os = "emscripten"))]`.

## Control Flow

the compiler processes top-level declarations and expressions as the test body. declared items establish the types/functions under test: fn `assert_eq`, trait `FloatToInt`, fn `cast`, fn `cast_unchecked`, fn `test_both_cast`, fn `casts`, fn `run`, and macro `test`. top-level constant/static state includes 3 const item(s) and 0 static item(s). the main exercised operations are asserted equality, overflowing arithmetic APIs, wrapping arithmetic APIs, `for` loops, `as` casts, division, addition, subtraction/negation, and multiplication/deref.

## Dependencies

Explicit imports/crates are `extern crate test`, `use self::test::black_box`, and `use std::fmt::Debug`. Crate attributes/feature gates include `#[track_caller]`, `#[inline(never)]`, and `#[cfg(not(target_os = "emscripten"))]`. The report intentionally does not rely on adjacent `.stderr`, `.fixed`, or unlisted auxiliary files; expected behavior is inferred from this source and its in-source annotations only.

## Integration Points

It integrates with rustc parsing, type checking, const evaluation, MIR building, overflow instrumentation, codegen assumptions, and the UI test harness for numeric regressions.

## Risks

Numeric tests are sensitive to debug assertions, target pointer width, rounding modes, feature gates, and exact diagnostic wording for overflow or invalid casts. For run-pass behavior, assertions can hide platform assumptions if literals, pointer widths, or layouts differ by target. Target filters or ignore directives should be preserved unless the underlying platform constraint has been revalidated. Floating-point expectations are vulnerable to rounding, NaN payload/sign behavior, feature availability, and backend lowering differences.

## Test and Build Signals

Source directives include `ignore-auxiliary (used by `./saturating-float-casts.rs` and `./saturating-float-casts-wasm.rs`)`. There are no inline `//~` diagnostic expectations; success, panic behavior, or build mode is controlled by the directives and assertions. Runtime or const assertions in the file are direct pass/fail signals when the harness runs the test binary. A focused validation command would use the Rust UI test harness for this single path rather than running unrelated project tests.
