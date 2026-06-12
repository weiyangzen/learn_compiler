# Research: sources/rust/compiler/rustc_mir_build/src/builder/expr/as_operand.rs

## Purpose

`as_operand.rs` lowers THIR expressions into MIR operands that are valid for a defined temporary lifetime. It decides when constants can be used directly, when a fresh temporary must be created, and how call operands differ for unsized function parameters.

## Important APIs and Data Structures

- `local_temp_lifetime` returns a `TempLifetime` scoped to the current local scope.
- `as_local_operand` lowers an expression to an operand valid until the end of the current scope expression.
- `as_local_call_operand` is the call-argument variant and delegates to `as_call_operand`.
- `as_operand` is the main lowering function. It uses `Category::of`, `as_constant`, `as_temp`, `LocalInfo`, and `NeedsTemporary`.
- `as_call_operand` handles the special unsized-parameter deref-of-box lowering when the feature is enabled.

## Control Flow

Scope expressions are lowered inside `in_scope` with explicit lint level information. For constants, `as_operand` can return an `Operand::Constant` directly when no temporary is required or when the value does not need drop. Otherwise it asks `as_temp` to materialize the expression, optionally rewrites the temp's `LocalInfo`, and returns `Operand::Move` from that temp.

`as_call_operand` first handles scope wrappers, then checks `unsized_fn_params`. If an unsized by-value argument is a deref expression, it materializes the dereferenced base into a sized temporary and returns a move from `*tmp`, avoiding creation of an unsized local. All other cases fall back to `as_operand`.

## Dependencies

The file depends on MIR operand/place/local types, THIR expressions, temporary lifetimes, `Category`, scope/lint machinery, builder block threading (`BlockAnd`, `BlockAndExtension`), and the `NeedsTemporary` policy. It queries type properties through `TyCtxt` and the builder typing environment.

## Integration Points

Operands produced here feed rvalues, calls, closure captures, binary operations, assignments, assertions, inline assembly operands, and pattern/match lowering. `as_temp` and `expr_into_dest` form the fallback cycle documented in `expr/mod.rs`, so category classification must match the implementation locations.

## Risks

Returned operands are only valid until their requested temp lifetime; returning them from a wider builder context can miscompile. Constant values that need drop must be materialized rather than used directly. The unsized call operand special case is feature-gated and narrowly recognizes deref expressions; changes to unsized argument lowering or box deref representation can invalidate it.

## Test/Build Signals

Signals include MIR tests for constant operands, non-Copy moves, temporaries with meaningful `LocalInfo`, scope lifetimes, call arguments, and `unsized_fn_params` examples. Borrow checker and drop-order tests are especially important because the file controls temporary materialization and validity.
