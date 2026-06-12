# Research: sources/rust/library/compiler-builtins/compiler-builtins/src/int/specialized_div_rem/delegate.rs

## Purpose
Defines `impl_delegate!`, a macro for implementing wide unsigned division by delegating chunks of work to half-width division. It also contains a SPARC-specific `u128_divide_sparc` helper.

## Important APIs/Data Structures
The macro accepts generated function name, zero-divide handler, half normalization function, half division function, half and double integer types, and bit widths. The SPARC helper writes the remainder through `&mut u128` and returns the quotient.

## Control Flow
Generated code decomposes operands into high/low halves, handles small divisors with short division, normalizes multiword divisors, estimates quotient pieces with half-width division, and corrects remainders. The SPARC helper follows a similar decomposition but is shaped to avoid unsupported operations in that backend.

## Dependencies
Depends on half-width division functions from `mod.rs`, normalization shift generation, and zero-divide handling. It is pure Rust but carefully avoids recursive compiler builtin expansion.

## Integration Points
Used by `u128_div_rem` and `u64_div_rem` on targets where delegating to half-width division is preferred over trifecta or asymmetric algorithms. `u128_divide_sparc` is re-exported for SPARC-specific `__udivti3` handling.

## Risks
Chunked quotient estimation has many boundary corrections. Recursive codegen back into the same builtin is a major design risk, especially on targets without native division. SPARC behavior must remain isolated by cfg.

## Test/Build Signals
Tests should compare quotient and remainder for random and adversarial values, divisors with high half zero/nonzero, normalization-shift boundaries, SPARC-target builds, and division by zero.
