# Research: sources/rust/library/compiler-builtins/compiler-builtins/src/hexagon/divdi3.s

## Purpose
Implements signed 64-bit integer division for Hexagon as `__hexagon_divdi3`, with `__qdsp_divdi3` alias.

## Important APIs/Data Structures
The dividend is in `r1:0`, divisor in `r3:2`, quotient in `r1:0`. Predicate registers track input signs and comparison outcomes. Register pairs hold shifted divisor, quotient bit, and remainder state.

## Control Flow
The routine records operand signs, converts both operands to absolute values, computes leading-zero counts to align the divisor, and runs a `loop0` restoring long-division loop. At return it conditionally negates the quotient if operand signs differ.

## Dependencies
Uses Hexagon `abs`, `cl0`, pair shifts, `cmp.gtu`, `vmux`, `loop0`, and the shared `FUNCTION_BEGIN`/`FUNCTION_END` macros defined by `func_macro.s`.

## Integration Points
Provides the Hexagon-specific signed `i64` division runtime symbol used instead of the generic Rust implementation when assembly builtins are enabled.

## Risks
Division by zero is not explicitly trapped here and follows target behavior. The `i64::MIN / -1` overflow case depends on wrapping absolute/negation semantics. Off-by-one alignment in `cl0`-derived loop counts would corrupt quotient bits.

## Test/Build Signals
Tests should include all sign combinations, small quotient early returns, exact division, large high-bit operands, `i64::MIN`, divisor larger than dividend magnitude, and alias resolution.
