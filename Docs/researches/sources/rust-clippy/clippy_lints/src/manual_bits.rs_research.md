# Research: sources/rust-clippy/clippy_lints/src/manual_bits.rs

## Purpose
Implements `MANUAL_BITS`, replacing `size_of::<T>() * 8` for integer types with `T::BITS`.

## Important APIs/Data Structures
`ManualBits` stores MSRV. Helpers `get_one_size_of_ty`, `get_size_of_ty`, `create_sugg`, and `is_ty_conversion` identify `mem::size_of::<T>()` and determine whether to cast or parenthesize the suggestion.

## Control Flow
`check_expr` matches non-expanded multiplication where exactly one side is `size_of::<T>()`, the other is literal `8`, all operands share syntax context, and `T` is a primitive integer. It retrieves the original type span and suggests `T::BITS`, adding `as usize` except when the parent already casts or `try_into`s.

## Dependencies
Uses HIR call/path/generic argument inspection, diagnostic item `mem_size_of`, type checking, MSRV `INTEGER_BITS`, and source snippets with context.

## Integration Points
Standalone late lint. It integrates with parent-expression lookup to avoid redundant casts in surrounding conversion contexts.

## Risks
Only primitive integer `T` is linted. Parent-context handling covers common casts but could miss unusual conversions or precedence contexts.

## Test/Build Signals
Tests should cover left/right operand ordering, integer versus non-integer types, parent casts, method conversions, macro expansion, MSRV gating, and precedence-sensitive parents.
