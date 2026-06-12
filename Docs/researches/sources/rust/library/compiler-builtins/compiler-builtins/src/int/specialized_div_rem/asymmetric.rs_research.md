# Research: sources/rust/library/compiler-builtins/compiler-builtins/src/int/specialized_div_rem/asymmetric.rs

## Purpose
Defines `impl_asymmetric!`, a macro for building wide unsigned division from an architecture instruction that divides a double-width numerator by a half-width divisor.

## Important APIs/Data Structures
Macro parameters include the generated function name, zero-division handler, half-width division function, asymmetric hardware division function, bit widths, and integer types. It returns `(quotient, remainder)`.

## Control Flow
The generated function splits dividend and divisor into high/low halves. If the divisor fits in the half-width type, it uses direct asymmetric division or short division. Otherwise it estimates a quotient from significant high bits, corrects the estimate by multiplication/subtraction, and adjusts if the remainder is still at least the divisor.

## Dependencies
Depends on caller-supplied division functions and integer primitive operations. It is imported by `specialized_div_rem/mod.rs` for x86 and x86_64 architecture-specific paths.

## Integration Points
Used when `feature = "arch"` exposes inline assembly helpers such as `u128_by_u64_div_rem` or `u64_by_u32_div_rem`.

## Risks
Unsafe calls assume quotient-fit preconditions for the hardware division helpers. Estimate correction is sensitive to off-by-one errors and full-width multiplication overflow semantics.

## Test/Build Signals
Tests should compare quotient/remainder against native division for random values, high-half divisors, half-width divisors, quotient-boundary cases, and division by zero behavior through `zero_div_fn`.
