# Research: sources/rust/compiler/rustc_mir_build/src/builder/expr/as_rvalue.rs

## Purpose

`as_rvalue.rs` lowers THIR expressions into MIR `Rvalue`s when the expression is naturally represented as a single assignment right-hand side. It also builds overflow-checked arithmetic and helper constants used by those checks.

## Important APIs and Data Structures

- `as_local_rvalue` lowers into an rvalue valid for the current local scope.
- `as_rvalue` handles thread-local refs, repeats, unary/binary ops, casts, pointer coercions, arrays, tuples, closures/coroutines, assignments-as-unit, constants, unsafe binders, reborrows, and fallback through operands.
- `build_binary_op` emits MIR for arithmetic with overflow, shift, division, and remainder checks.
- Helper methods include `check_constness`, `build_zero_repeat`, `limit_capture_mutability`, `neg_1_literal`, and `minval_literal`.
- Key MIR forms include `Rvalue::BinaryOp`, `UnaryOp`, `Cast`, `Aggregate`, `Repeat`, `ThreadLocalRef`, `Ref`, `Reborrow`, and `Use`.

## Control Flow

`as_rvalue` handles scopes with `in_scope`. For repeat expressions, a zero-length repeat is special: constant elements need no work, while non-constant moved elements may still need a drop path. Binary and unary operations lower operands first and then add runtime assertions when overflow checking requires it. Enum-to-integer casts are expanded into discriminant extraction followed by a cast.

Aggregates collect field operands before creating an `Aggregate` rvalue. Closure lowering first emits fake reads, then builds upvar operands, using place consumption for place captures and `limit_capture_mutability` for mutable-borrow captures of immutable variables. Expressions that do not have native rvalue forms fall back to an operand and `Rvalue::Use`.

## Dependencies

This file depends on MIR rvalue, aggregate, operand, assertion, and cast types; THIR expression kinds; type utilities for casts, integer layout, pointer coercions, closure/coroutine upvar args; span handling; and builder APIs from `as_operand`, `as_place`, `as_temp`, `stmt_expr`, CFG, scope, and temp creation.

## Integration Points

`expr_into_dest` uses `as_local_rvalue` for expressions classified as `RvalueFunc::AsRvalue`. Assignment and statement lowering use it to compute right-hand sides. The arithmetic checks integrate with `Builder::assert`, so generated MIR includes explicit runtime assertions before executing operations that can fail.

## Risks

The fallback cycle among `as_rvalue`, `as_operand`, `as_temp`, and `expr_into_dest` depends on correct `Category` classification. Overflow checks must preserve operand values with `to_copy` where reused. Zero-length repeat handling must still drop moved non-constant operands when appropriate. Closure capture lowering is sensitive to fake-read order and mutability limits, which affect borrow checking.

## Test/Build Signals

Signals include MIR tests for checked add/sub/mul, shifts, division and remainder by zero, signed min divided by `-1`, enum casts, pointer coercions, zero-length repeats with drops, closure/coroutine captures, fake reads, assignment expressions returning unit, and reborrows. Build signals appear if MIR rvalue variants, aggregate kinds, or THIR closure data change.
