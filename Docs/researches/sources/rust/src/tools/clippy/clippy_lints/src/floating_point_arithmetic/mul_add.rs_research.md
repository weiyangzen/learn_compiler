# Research: sources/rust/src/tools/clippy/clippy_lints/src/floating_point_arithmetic/mul_add.rs

## Purpose
Detects floating-point multiply-add/subtract patterns and suggests `.mul_add(...)` under `SUBOPTIMAL_FLOPS`.

## Important APIs/Data Structures
`is_float_mul_expr` extracts `lhs * rhs` when both sides are floating point. `check` handles binary `+`/`-` and assignment `+=`/`-=`.

## Control Flow
The lint skips expressions that are part of a `.sqrt()` hypotenuse candidate to avoid conflicting suggestions. It rejects ambiguous literal/type situations. It then chooses the multiplication operands and addend, accounts for subtraction sign, and emits either `recv.mul_add(arg1, arg2)` or assignment-form `lhs = recv.mul_add(arg1, lhs)`.

## Dependencies
Uses `get_parent_expr`, `has_ambiguous_literal_in_expr`, `Sugg`, shared `hypot::detect`, HIR binary/assign-op structures, and `prepare_receiver_sugg`.

## Integration Points
Called from the floating-point dispatcher for non-method expressions in std contexts.

## Risks
`mul_add` has fused rounding semantics, which is usually more accurate but can produce different least-significant bits. Assignment rewrites must preserve receiver and addend roles.

## Test/Build Signals
Tests should include addition, subtraction, `+=`, `-=`, multiplication on either side, ambiguous float literals, hypot suppression, negative suggestions, and receiver suffix insertion.
