# Research: sources/rust/src/librustdoc/clean/utils/tests.rs

## Purpose
This file provides unit coverage for one formatting helper in `clean/utils.rs`: grouping decimal integer digits with underscore separators while preserving optional negativity.

## Important APIs/data structures
- `int_format_decimal` is a single `#[test]` function.
- The test calls private helper `format_integer_with_underscore_sep(num, is_negative)` through `use super::*`.

## Control flow
The test directly compares formatted outputs for three positive inputs and the same three inputs with the negative flag set. It covers multi-group numbers, numbers below the grouping threshold, and numbers with a non-even number of groups.

## Dependencies
The only dependency is the parent `clean::utils` module. No rustc session or HIR state is needed, so this is a cheap local unit test.

## Integration points
The covered helper is used by `print_const_with_custom_print_scalar` when rustdoc renders evaluated integer constants with `with_underscores` enabled. Failures here would indicate changed display formatting for constants in generated docs.

## Risks
The coverage is intentionally narrow: it checks base-10 grouping and negative prefix handling, but not zero, very large `u128` values, signed min edge cases, or interaction with type suffix rendering.

## Test/build signals
This file itself is a rust unit test module compiled only under `#[cfg(test)]`. Passing tests signal that the formatting helper preserves expected underscore placement.
