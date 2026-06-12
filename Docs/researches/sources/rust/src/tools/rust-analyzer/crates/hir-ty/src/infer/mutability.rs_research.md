# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/infer/mutability.rs

## Purpose

This file performs a second pass over inferred expression adjustments to decide whether place operations are used in mutable or immutable contexts. The primary effect is converting previously resolved immutable overloaded place operators, such as `Deref` and `Index`, into their mutable counterparts, `DerefMut` and `IndexMut`, when an expression is assigned through, borrowed mutably, or matched by `ref mut` binding context.

## Important APIs and Data Structures

- `infer_mut_body` starts mutability analysis from the body expression with immutable context.
- `infer_mut_expr` walks expression adjustments in reverse and propagates the effective mutability through borrows and derefs.
- `infer_mut_expr_without_adjust` recursively traverses the raw HIR expression tree after adjustment processing.
- `pat_bound_mutability` and `pat_iter_bound_mutability` inspect patterns for `ref mut` bindings.
- `PlaceOp` from `place_op.rs` identifies mutable-convertible place operations: deref and index.
- `Adjust`, `AutoBorrow`, and `OverloadedDeref` are updated when overloaded derefs or borrows need mutable treatment.

## Control Flow

`infer_mut_body` calls `infer_mut_expr` on the root. `infer_mut_expr` first checks whether the expression has adjustments. It walks them from the outside in so it can see the context imposed by later adjustments. Plain never, builtin deref, and pointer adjustments do not change the mutability decision. Overloaded deref adjustments are rewritten to `OverloadedDeref(Mut)` when the context is mutable; the code also attempts to register `DerefMut` obligations through `try_mutable_overloaded_place_op`. Borrow adjustments update the current mutability from the borrow kind, because `&mut place` and raw mutable pointers require the operand place to be mutable.

After processing adjustments, `infer_mut_expr_without_adjust` recursively visits subexpressions with the mutability appropriate to their syntactic role. Assignment lhs expressions are visited with `Mut`, while rhs expressions, conditions, call arguments, guards, returns, casts, closures, arrays, and most ordinary subexpressions are visited with `Not`. Indexing and unary deref expressions call `convert_place_op_to_mutable` before recursing into the base when the containing context is mutable. Field access forwards the same mutability to the receiver.

Pattern-sensitive contexts are handled for let expressions, let statements, and match scrutinees. If a pattern contains any `ref mut` binding, the expression being matched or initialized is treated as a mutable place context. For destructuring assignment, pattern expression nodes on the target side are walked and expression patterns are visited as mutable assignment targets.

## Dependencies

This file depends on HIR expression and pattern shapes from `hir_def::hir`, `rustc_ast_ir::Mutability`, adjustment types from `crate`, `lower_mutability`, and mutable place conversion helpers in `place_op.rs`. It relies on the inference result side tables populated by the primary expression inference pass: expression types, adjustments, method resolutions, and binding modes.

## Integration Points

The pass integrates with overloaded deref/index inference by rewriting method resolutions and adjustments after the original immutable resolution has already been recorded. It also registers additional trait obligations for `DerefMut` and `IndexMut` when mutable contexts require them. Pattern inference contributes through recorded binding modes and HIR binding annotations, while expression inference contributes all expression adjustment chains this pass rewrites.

## Risks

The pass is order-sensitive because it interprets existing adjustment chains in reverse and then mutates them. If expression inference changes adjustment ordering, mutable conversion may target the wrong source type. Pattern mutability detection based on `RefMut` bindings must stay consistent with match ergonomics and pattern inference results. The conversion for index operations uses adjusted index expression types even though comments note rustc avoids some forms due to coercion and region-checking concerns, so parity-sensitive changes may affect edge cases. Missing a mutable context can leave an immutable operator resolution where mutable access is required; over-converting can add unnecessary or wrong trait obligations.

## Test and Build Signals

Strong signals include tests for assignment through `*x`, `x[i]`, field projections, `&mut *x`, `&mut x[i]`, `let ref mut`, match arms with `ref mut`, destructuring assignment, and overloaded `Deref`/`DerefMut` plus `Index`/`IndexMut`. Build signals are successful `hir-ty` compilation and stable recorded adjustments/method resolutions after running the mutability pass.
