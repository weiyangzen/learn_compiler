# Research: sources/rust/library/coretests/tests/num/dec2flt/decimal.rs

## Purpose
`decimal.rs` tests the fast-path conversion behavior of the internal decimal representation used by decimal-to-float parsing.

## Important APIs/Data Structures
- `core::num::imp::dec2flt::decimal::Decimal`.
- `Decimal { exponent, mantissa, negative, many_digits }`.
- `Decimal::try_fast_path::<F>()`.
- Type alias `FPath<F>` describes a decimal tuple and expected optional float.

## Control Flow
Static test tables for `f32` and `f64`, plus a gated `f16` table, are iterated. Each row constructs a `Decimal`, calls `try_fast_path`, and compares against the expected `Option<F>`. The current rows are zero-value sanity cases.

## Dependencies
- Depends on private `dec2flt::decimal` internals.
- `f16` coverage is gated by `target_has_reliable_f16`.

## Integration Points
- Included by `dec2flt/mod.rs`.
- Provides direct coverage of the fast-path branch before broader parser tests exercise full string parsing.

## Risks
- Current fixtures are minimal; they prove wiring and zero handling but do not cover many nonzero fast-path cases.
- Because the API is private, field names and behavior may change with implementation refactors.

## Test/Build Signals
- Passing indicates `Decimal::try_fast_path` handles the included table rows consistently for available float types.
- Build failures likely indicate private decimal representation or feature-gating changes.
