# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/mir/lower/as_place.rs

## Purpose

This file specializes MIR lowering for expressions used as places. It decides whether an expression can be represented as an lvalue `Place`, when an rvalue must be materialized into a temporary, and how projections such as deref, field access, indexing, overloaded `Deref`, and overloaded `Index` become MIR place projections or calls.

## Important APIs/Data Structures

- `lower_expr_as_place` is the public entry from the main lowering context and applies inferred adjustments when present.
- `lower_expr_as_place_without_adjust` lowers direct HIR lvalues: local paths, statics, derefs, fields, and indexing.
- `lower_expr_as_place_with_adjust` applies adjustment chains, including builtin deref, overloaded deref, borrow/pointer adjustments, and rvalue fallback.
- `lower_expr_to_some_place_without_adjust` and `lower_expr_to_some_place_with_adjust` materialize rvalues into temporaries.
- `lower_overloaded_index` and `lower_overloaded_deref` synthesize trait-call MIR and dereference the returned reference.

## Control Flow

The caller passes the current block, expression id, and `upgrade_rvalue` flag. If the expression is a true place, this module returns a `Place` and the current block. If it is not a legal place but `upgrade_rvalue` is allowed, it allocates a temporary and delegates to expression-to-place lowering. If mutation would target a non-place and upgrades are disallowed, it returns `MutatingRvalue`.

Path expressions resolve local bindings directly to their binding locals. Statics are represented by assigning a `Static` operand into a reference temporary and returning its dereference. Builtin deref and field expressions extend the projection list. Builtin array/slice indexing evaluates the index into a temporary local and adds an `Index` projection.

For overloaded indexing, the module calls the resolved `Index` or `IndexMut` method with the base and index operands, stores the returned reference in a temporary, and returns its dereference. For overloaded deref, it first borrows the base place, calls the relevant `Deref` or `DerefMut` lang item, and returns the dereferenced result reference.

## Dependencies

- Uses `MirLowerCtx` helpers for temporaries, assignments, calls, type lookup, adjustments, and projection interning.
- Relies on inference data for expression adjustments, method resolution, adjusted types, and original types.
- Depends on resolver output from `lower.rs` imports for local and static path resolution.
- Uses next-solver `Ty`, `Region`, and generic argument construction for synthesized references and function definitions.
- Requires `Deref` and `DerefMut` lang items for overloaded dereference.

## Integration Points

- Main expression lowering calls this module whenever an expression is needed as a place or as a copyable operand source.
- Assignment lowering uses `upgrade_rvalue = false` to reject illegal mutation of rvalues.
- Pattern assignment and destructuring rely on the returned places for left-hand side expressions.
- Overloaded indexing and deref integrate trait method resolution with MIR call terminators while still exposing the final target as a place.

## Risks

- The `upgrade_rvalue` distinction is easy to misuse; allowing it in mutation contexts would accept writes to temporaries.
- Overloaded deref/index lowering depends on correct lang-item and method resolution. Missing lang items produce `LangItemNotFound` or unresolved-method errors.
- Builtin indexing strips only the final base adjustment; incorrect adjustment handling can produce wrong base places.
- Static lowering fabricates a reference temporary before dereferencing, so incorrect reference type or region construction can affect later borrow checking.
- Unsupported or unexpected HIR projections fall back to rvalue materialization, which may hide missed place optimizations.

## Test/Build Signals

- MIR lowering regression tests cover projection-related failures.
- Interpreter tests exercise overloaded deref, overloaded index, slice length preservation, and mutation/error behavior.
- Borrow checking tests are important for validating that place projections and storage lifetimes are correct.
- Pretty-printed MIR should show expected field, deref, index, and call/deref sequences for place expressions.
