# Research: sources/rust/src/tools/test-float-parse/src/gen_/exhaustive.rs

## Purpose

This generator enumerates every bit pattern for a float type and writes each value back as exponential text for parse validation. It is used only for float types small enough to complete in practical time.

## Important APIs and Data Structures

Important APIs are `Exhaustive<F>`, the `Generator<F>` implementation, `RangeInclusive<F::Int>`, `F::from_bits`, and `write!(s, "{ctx:e}")`. The write context is the float value itself.

## Control Flow

`new` creates an inclusive range from zero to the maximum integer bit pattern. `next` converts the next integer into a float, and `write_string` formats that float in exponential notation for the validator.

## Dependencies

Dependencies are the crate's `Float`, `Generator`, and `Int` traits plus standard formatting and range iteration. It relies on `RangeInclusive<F::Int>` being an iterator, which is enforced at registration for supported types.

## Integration Points

It integrates through `register_float`, which registers exhaustive tests only when `F::BITS` is at or below the crate cutoff. The runner then consumes it in parallel through `par_bridge`.

## Risks

Risks are scale and integer shift limits: `total_tests` uses `checked_shl` and will panic for types with more than `u64::MAX` possible cases. Running exhaustive f32 is already expensive, so accidental registration for wider floats would be severe.

## Test and Build Signals

Signals include `test-float-parse --list` showing exhaustive tests for supported types and selected execution with filters. Unit tests indirectly exercise the shared validator rather than this full generator due to cost.
