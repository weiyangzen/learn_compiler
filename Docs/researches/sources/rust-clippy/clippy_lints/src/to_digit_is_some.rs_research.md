# Research: sources/rust-clippy/clippy_lints/src/to_digit_is_some.rs

## Purpose
Implements the `TO_DIGIT_IS_SOME` style lint. It replaces `.to_digit(radix).is_some()` with the clearer `is_digit(radix)` form.

## Important APIs/Data Structures
`ToDigitIsSome` stores `Msrv`. The pass recognizes both method form `c.to_digit(radix).is_some()` and associated function form `char::to_digit(c, radix).is_some()`.

## Control Flow
`check_expr` matches zero-argument `.is_some()` calls. It then inspects the receiver for either a `to_digit` method call on a `char`-typed expression or a call resolving to diagnostic item `char_to_digit`. If the code is not const, or MSRV supports const `char::is_digit`, it emits a machine-applicable replacement.

## Dependencies
The lint depends on HIR method/call matching, adjusted type checks for `char`, diagnostic item resolution, const-context detection, MSRV `CONST_CHAR_IS_DIGIT`, and snippet extraction.

## Integration Points
It integrates with configuration through MSRV and with const-evaluation constraints so suggestions do not introduce APIs unavailable in const contexts for the configured version.

## Risks
The matcher is intentionally specific to `.is_some()` and does not cover equivalent matches such as `matches!(c.to_digit(r), Some(_))`. Snippet failures can downgrade applicability.

## Test/Build Signals
No inline tests are present. UI tests should cover method and associated forms, const contexts with MSRV variations, non-char receivers, and unrelated `is_some` chains.
