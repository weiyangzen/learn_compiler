# Research: sources/rust/library/compiler-builtins/compiler-builtins/src/int/specialized_div_rem/trifecta.rs

## Purpose
Defines `impl_trifecta!`, a wide unsigned division algorithm intended for architectures where multiplication makes it faster than the delegate approach.

## Important APIs/Data Structures
Macro parameters include generated function name, zero-divide handler, half division function, half bit count, half type, full-width type, and signed full-width type. The generated function returns `(quotient, remainder)`.

## Control Flow
The algorithm handles small divisors with half-width division, then uses normalization, quotient estimation, multiplication, and correction steps to compute full-width quotient/remainder. It avoids some delegate-style normalization complications by using multiplication to validate and repair estimates.

## Dependencies
Depends on a half-width division function, full-width multiplication, wrapping arithmetic, and zero-division handling. `mod.rs` selects it for some 128-bit paths when target cfgs indicate it is preferable.

## Integration Points
Instantiates `u128_div_rem` on targets where `impl_trifecta!` is selected. It is part of the unsigned division backend used by `int/udiv.rs`.

## Risks
Performance assumptions are target-specific. Quotient estimate correction and multiplication overflow behavior are delicate. Using it on a target with slow multiplication may regress code size or speed.

## Test/Build Signals
Tests should include high-half divisors, quotient near half/full-width boundaries, exact division, random 128-bit values, and target builds that select the trifecta cfg path.
