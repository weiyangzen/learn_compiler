# Research: sources/rust/src/tools/test-float-parse/src/validate.rs

## Purpose

This module performs exact correctness checking for float parsing. It parses an input through Rust's `FromStr`, independently converts the same string to an exact rational, decodes the resulting float bits, and verifies rounding behavior.

## Important APIs and Data Structures

Important APIs and data structures include `Constants`, `validate<F>`, `FloatRes<F>`, `CheckError`, `Rational`, cached `POWERS_OF_TEN`, `POWERS_OF_TWO_RANGE`, `decode`, and `FloatRes::validate_real`. It uses `BigInt` and `BigRational` for exact arithmetic.

## Control Flow

`validate` catches parser panics, parses the input as `F`, decodes special or real float representation, parses the input into `Rational`, and calls `FloatRes::check`. Real values are compared by reconstructing `sig * 2^exp`, measuring error, allowing less than half ULP, and enforcing round-to-even at exact midpoints.

## Dependencies

Dependencies are `num` big integer/rational traits, `LazyLock` caches, the crate's `Float`, `Int`, and `CheckFailure` types, and standard `FromStr`. It assumes generated decimal exponents stay within the cached powers-of-ten range unless explicitly handled.

## Integration Points

It integrates with every generator through `test_runner`; generator strings are only considered successful if this validator accepts the parsed result. The `Constants::new` function is called per float type through `Float::constants`.

## Risks

Risks include cache-range panics for exponents outside `-5000..=5000`, exact-rational performance on very long inputs, and subtle rounding logic around subnormals, infinities, signed zero, and NaN spellings. Any error here can invert the meaning of the whole test tool.

## Test and Build Signals

Signals are the unit tests in `validate/tests.rs`, selected generator runs, and failure messages that include `CheckFailure`, original input, and decoded `FloatRes`.
