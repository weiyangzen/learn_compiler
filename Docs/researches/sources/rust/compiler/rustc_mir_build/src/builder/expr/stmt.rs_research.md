# Research: sources/rust/compiler/rustc_mir_build/src/builder/expr/stmt.rs

## Purpose

`stmt.rs` lowers THIR expressions used as statements, especially expressions that do not need a value destination. It handles assignment, compound assignment, control-flow statements, tail calls through `become`, and general expression statements whose result is ignored.

## Important APIs and Data Structures

- `Builder::stmt_expr` is the sole API in this file.
- It uses `BreakableTarget`, `BlockFrame`, `BlockTailInfo`, `TempLifetime`, `TerminatorKind::TailCall`, and standard MIR assignment/rvalue structures.
- It calls `as_local_rvalue`, `as_local_operand`, `as_local_call_operand`, `as_place`, `build_binary_op`, `as_temp`, `break_scope`, `break_const_continuable_scope`, and `break_for_tail_call`.

## Control Flow

Scopes are entered with explicit lint levels. Simple assignments evaluate the RHS before the LHS; if the LHS type needs drop, lowering emits drop-and-replace, otherwise it assigns directly. Compound assignments evaluate RHS first, then the LHS place, build the binary operation, and assign the result.

Continue, break, const-continue, and return delegate to the appropriate break-scope machinery. `Become` is validated by earlier THIR checks and lowered as a `TailCall` terminator after evaluating the callee and call operands and preparing the tail-call break. For any other statement expression, a temporary is created with the statement scope so side effects happen and the ignored result can be dropped.

## Dependencies

This file depends on THIR expression forms, MIR terminators and statements, region scopes, span bug reporting, scope/break management, expression lowering helpers, and CFG assignment/termination helpers.

## Integration Points

`expr_into_dest` delegates assignment-like and diverging expressions to `stmt_expr` when it needs statement semantics. Block lowering uses `stmt_expr` for expression statements. Tail-call lowering integrates here because `become` is statement/control-flow-like rather than a normal rvalue.

## Risks

Assignments intentionally evaluate right-to-left to match borrow-checker expectations around indexed assignments and overloaded operators. Changing this order can cause borrow-check regressions. General expression statements require a statement scope; calling that path without one asserts. Tail-call lowering assumes THIR tail-call checks have guaranteed a scoped call shape. Adjusting ignored-tail-expression spans affects diagnostics and temp metadata.

## Test/Build Signals

Signals include tests for assignment evaluation order, drop-and-replace on assignment to drop types, compound assignment, breaks/continues/returns in statement position, const-continue, `become` tail calls, ignored block tail expressions, and temporary drop scopes for statement expressions.
