# Research: sources/rust/library/compiler-builtins/libm/src/math/remquo.rs

## Purpose
Implements f64 `remquo`, returning the IEEE remainder and low quotient bits.

## Important APIs/Data Structures
Public API is `remquo(x: f64, y: f64) -> (f64, i32)`. It works through normalized significand integers in u64 variables.

## Control Flow
Handles invalid divisor/NaN/infinite cases, zero dividend, normalizes subnormal and normal operands, performs binary long division to compute remainder and quotient, rescales the remainder, applies round-to-nearest-even tie handling, masks quotient bits, and restores signs.

## Dependencies
No explicit imports.

## Integration Points
Used by `remainder.rs`; exported by `mod.rs`.

## Risks
Contains a TODO stating the quotient increment matches musl behavior but is incorrect. Wrapping increment avoids overflow panic but may preserve a known semantic issue.

## Test/Build Signals
Inline test covers a quotient-overflow regression. Optional `assert_no_panic` is present.
