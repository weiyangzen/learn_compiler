# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/infer/expr.rs

## Purpose

This file is the central expression type-inference engine for rust-analyzer's `hir-ty` crate. It walks HIR expressions, computes expression types, records adjustments and resolutions, emits inference diagnostics, tracks divergence, and delegates specialized work to sibling inference modules for patterns, operators, paths, place operators, casts, closures, coercions, and method resolution.

The entry points are `infer_expr`, `infer_expr_coerce`, `infer_expr_suptype_coerce_never`, `infer_expr_no_expect`, and the main dispatcher `infer_expr_inner`. The file also provides shared expression utilities such as assignment-lhs validation, never-read handling, block/break context handling, field lookup, method-call argument checking, and return coercion integration.

## Important APIs and Data Structures

- `ExprIsRead` distinguishes expression contexts that read a value from place-only contexts. It feeds never-type coercion and divergence behavior.
- `infer_expr_inner` is the main match over `hir_def::hir::Expr`, covering control flow, calls, records, field access, arrays, literals, inline asm, assignments, ranges, references, loops, returns, and other expression forms.
- `CoerceMany` is used for branch-like expressions and break/return aggregation, including `if`, `match`, loops, blocks, arrays, and function returns.
- `BreakableContext`, `BreakableKind`, `find_breakable`, and `find_continuable` manage labeled blocks and loops for `break` and `continue`.
- Result side tables updated here include `type_of_expr`, `expr_adjustments`, `field_resolutions`, method resolutions, variant resolutions, binding and pattern types through delegated pattern inference, diagnostics, deferred casts, and tuple field access metadata.
- `TupleArgumentsFlag` controls call checking for normal calls versus call-operator style tupled arguments.

## Control Flow

Expression inference begins with one of the public wrapper methods. The wrappers call `infer_expr_inner` and then enforce the expected type by equality, subtyping, or coercion depending on the wrapper. `infer_expr_coerce_never` and `infer_expr_suptype_coerce_never` special-case `!` so never-to-any coercions can be inserted even when general coercions are not allowed.

`infer_expr_inner` dispatches by expression kind. Control-flow expressions create or adjust branch expectations, infer each branch, combine branch divergence, and complete `CoerceMany`. Blocks update the resolver to the inner scope, infer statements, infer let patterns via `infer_top_pat`, and handle tail expression or implicit unit. Loops create a breakable context and return either the completed break type or `!`.

Calls and method calls infer the callee/receiver, resolve the callable or method, instantiate signatures, and call `check_call_arguments`. That helper first uses parent expectations to guide argument inference, then checks non-closure arguments before closures, registers obligations, handles variadics and argument count diagnostics, and emits mismatches where appropriate.

Field access infers the receiver as a place, autoderefs through `lookup_field`, records field resolutions and adjustments, and falls back to method or associated function recovery for better diagnostics. Assignments infer the lhs first for ordinary assignment but use pattern inference for destructuring assignment. Inline asm infers operands, applies pointer/function-pointer coercions for inputs, and returns `!` for `NORETURN` or naked asm.

At the end of every expression, the inferred type is shallowly populated with type variables, written to `type_of_expr`, and used to update `self.diverges` if the expression has type `!` and its context constitutes a read.

## Dependencies

This file depends on HIR expression and pattern definitions from `hir_def`, name resolution, signature and variant metadata, builtin literal typing, lower mutability handling, method resolution, the next trait solver's `Ty`, `TyKind`, `FnSig`, obligations, and inference table APIs. It calls sibling inference functionality from `pat.rs`, `op.rs`, `path.rs`, `place_op.rs`, `coerce`, `cast`, and closure/call support elsewhere in the same module tree.

## Integration Points

- Pattern inference is invoked for `let`, match arms, destructuring assignments, and bindings inside statements.
- Path expression inference delegates to `infer_path` in `path.rs` after updating resolver scope.
- Binary/unary operator inference delegates to `op.rs` and place deref/indexing delegates to `place_op.rs`.
- Method and field resolution write side-table results consumed by IDE features and later lowering.
- Return, break, branch, array, and block typing all integrate with coercion tracking.
- Diagnostics are emitted through `InferenceDiagnostic` variants for unresolved identifiers, fields, methods, invalid assignment lhs, type holes, private fields/items, bad break/continue, mismatched arguments, and other local errors.

## Risks

The main risk is behavioral coupling: changes to readness, divergence, coercion choice, resolver scope, or expression adjustments can silently affect many expression forms. The code has several compatibility-sensitive branches for never coercion, functional record update, inline asm input coercions, destructuring assignments, and closure argument ordering. Field and method recovery paths intentionally continue after errors; changing them may reduce IDE resilience. `check_call_arguments` has speculative "fudged" inference and closure deferral, so small changes can shift diagnostics or inference outcomes.

## Test and Build Signals

Good signals are `hir-ty` inference tests covering expression typing, never coercions, branch coercions, calls and methods, field access, ranges, inline asm, assignments, destructuring assignment, records, and argument count diagnostics. Build-level signals include successful compilation of `hir-ty` and rust-analyzer, plus no regressions in tests that assert recorded adjustments, method/field resolutions, and emitted inference diagnostics.
