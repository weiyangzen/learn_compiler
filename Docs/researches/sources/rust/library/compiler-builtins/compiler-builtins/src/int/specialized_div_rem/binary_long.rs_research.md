# Research: sources/rust/library/compiler-builtins/compiler-builtins/src/int/specialized_div_rem/binary_long.rs

## Purpose
Defines `impl_binary_long!`, a macro that generates unsigned division/remainder using binary long division for targets without suitable hardware division.

## Important APIs/Data Structures
Macro inputs include the generated function, zero-division handler, normalization-shift function, bit width, unsigned type, signed type, and optional function attributes. The generated function returns `(quotient, remainder)`.

## Control Flow
After zero and `duo < div` checks, the active implementation normalizes the divisor, then iteratively subtracts and accumulates quotient bits using restoring or branch-conscious binary long division. The file also documents several alternate algorithms and tradeoffs in comments.

## Dependencies
Depends on a generated normalization shift function from `norm_shift.rs`, signed casts for subtract sign tests, and the caller's zero-divide handler.

## Integration Points
Instantiated by `specialized_div_rem/mod.rs` for generic `u32_div_rem` and some `u64_div_rem` configurations. It is the fallback foundation for targets lacking efficient smaller division instructions.

## Risks
The algorithm is branch and bit-shift heavy; exact behavior at normalization boundaries matters. Shifts by type width, sign-cast assumptions, and early termination predicates are the key hazards.

## Test/Build Signals
Tests should include exhaustive small widths if possible, random 32/64-bit cases, power-of-two divisors, exact divisions, quotient with many leading/trailing zeros, and division by zero handling.
