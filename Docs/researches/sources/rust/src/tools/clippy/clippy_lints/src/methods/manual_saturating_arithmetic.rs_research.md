# Research: sources/rust/src/tools/clippy/clippy_lints/src/methods/manual_saturating_arithmetic.rs

## Purpose
Detects checked arithmetic followed by fallback to a numeric bound and suggests the corresponding saturating arithmetic method.

## Important APIs/Data Structures
Entry points are `check_unwrap_or` and `check_sub_unwrap_or_default`. `CheckedArith` models add/sub/mul and maps to `saturating_*`. `MinMax` and `Sign` classify fallback bounds and signed literal direction.

## Control Flow
`check_unwrap_or` verifies integral arithmetic left-hand type, recognizes fallback min/max, maps the checked method symbol, and delegates to `check`. `check_sub_unwrap_or_default` handles unsigned subtraction defaulting to zero. `check` validates that the fallback bound corresponds to saturation semantics for signed or unsigned arithmetic, then suggests `lhs.saturating_add/sub/mul(rhs)`.

## Dependencies
Uses Clippy diagnostics and snippets, diagnostic resolution helpers, rustc type layout to calculate literal min/max values, HIR literal/path matching, and primitive type constants.

## Integration Points
Called by method-chain recognition around `checked_*().unwrap_or(...)` and `checked_sub().unwrap_or_default()`. Emits `MANUAL_SATURATING_ARITHMETIC`.

## Risks
Signed arithmetic is limited to literal RHS signs because multiplication may depend on lhs sign. Layout unwrap assumes integral types have a layout.

## Test/Build Signals
Tests should include signed and unsigned integer types, constants and literals for min/max, `max_value`/`min_value`, add/sub/mul, invalid bound combinations, and default unsigned subtraction.
