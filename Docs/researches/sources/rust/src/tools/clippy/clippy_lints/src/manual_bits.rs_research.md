# Research: sources/rust/src/tools/clippy/clippy_lints/src/manual_bits.rs

## Purpose
This file implements `MANUAL_BITS`, detecting `size_of::<T>() * 8` for integer types and suggesting `T::BITS`.

## Important APIs/Data Structures
`ManualBits` stores MSRV configuration. Helpers include `get_one_size_of_ty`, `get_size_of_ty`, `create_sugg`, and `is_ty_conversion`.

## Control Flow
`check_expr` matches a multiplication whose operands share the expression context, exactly one side is a `mem::size_of::<T>()` call, the other side is integer literal `8`, the resolved type is primitive int/uint, and MSRV supports integer `BITS`. It then suggests `T::BITS as usize`, omitting or parenthesizing the cast depending on the parent expression and existing casts/`try_into`.

## Dependencies
It uses diagnostic-item resolution for `mem_size_of`, HIR generic argument spans, typeck generic args, MSRV utilities, parent-expression discovery, snippet-with-context, and expression precedence-sensitive suggestion construction.

## Integration Points
Standalone lint pass configured by `Conf::msrv`. It reports `MANUAL_BITS`.

## Risks
Suggestion formatting depends on parent context. The lint is intentionally limited to integer types and exact multiplication by 8. Context mismatches suppress suggestions to avoid macro/source confusion.

## Test/Build Signals
Tests should include `size_of::<usize>() * 8`, reversed operands, casts, `try_into`, unary/method parent contexts requiring parentheses, non-integer types, macro contexts, and MSRV below `INTEGER_BITS`.
