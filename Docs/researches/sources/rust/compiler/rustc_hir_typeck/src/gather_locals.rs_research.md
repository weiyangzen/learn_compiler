# Research: sources/rust/compiler/rustc_hir_typeck/src/gather_locals.rs

## Purpose

`gather_locals.rs` initializes local variable and declaration types in `FnCtxt` before full expression checking writes resolved results. It covers `let` statements, `let` expressions, function parameters, and match-arm patterns, including user type annotations and `Sized` obligations for bindings.

## Important APIs and Data Structures

- `DeclOrigin` distinguishes `let` expressions from local declarations and preserves the optional `else` block for `let ... else`.
- `Declaration` abstracts over `hir::LetStmt` and `hir::LetExpr` with a common `hir_id`, pattern, optional type annotation, span, initializer, and origin.
- `GatherLocalsVisitor` owns a `FnCtxt` reference and tracks `outermost_fn_param_pat` to treat parameter patterns differently from ordinary pattern bindings.
- Entry points are `gather_from_local()`, `gather_from_let_expr()`, `gather_from_param()`, and `gather_from_arm()`.
- Internal helpers are `declare()` for declarations and `assign()` for inserting a local type or creating a fresh type variable.

## Control Flow

For a declaration, `declare()` lowers an explicit HIR type annotation if present, canonicalizes it as a user-provided type, stores that annotation in `typeck_results.user_provided_types`, and assigns the normalized type to the declaration HIR id. Without an annotation, `assign()` allocates a fresh inference variable. Pattern traversal then assigns fresh variables for each `PatKind::Binding`.

`visit_local()` and `visit_expr()` declare nested local/let-expression nodes found during traversal. `visit_pat()` applies `Sized` obligations to each binding: parameter bindings use `SizedArgumentType` unless `unsized_fn_params` is enabled, while ordinary locals use `VariableType`. Guard patterns are handled specially so guard-local gathering is not duplicated. `visit_fn()` is intentionally empty to avoid descending into nested closure/function bodies.

## Dependencies

The visitor depends on HIR intravisit traversal, pattern kinds, `FnCtxt` local type storage, HIR type lowering, user type annotation canonicalization, trait obligation cause codes, `Ty`, spans, and feature gates for `unsized_fn_params`.

## Integration Points

`lib.rs` imports `GatherLocalsVisitor`, and body checking uses it when entering locals, params, arms, and let expressions. The inserted entries in `fcx.locals` are later read by `FnCtxt::local_ty`, expression and pattern checking, and writeback into `TypeckResults`. User-provided type entries support diagnostics and later typeck result consumers.

## Risks

Missing a binding causes later writeback to ICE when a local type is requested but was never initialized. Visiting the same local twice previously risked overwriting, so `assign()` now detects duplicate assignment, emits a delayed bug, and returns the existing type to reduce cascading ambiguity. Traversing too deeply into nested bodies or guard expressions can initialize locals outside the current conceptual owner, so traversal boundaries are intentionally narrow.

## Test and Build Signals

Useful signals are compiler tests for `let`, `let else`, `if let` chains, match arms, tuple/destructuring patterns, closure and function parameter patterns, explicit type ascriptions, inferred array lengths from irrefutable patterns, and `unsized_fn_params`. Internal debug assertions or delayed bugs around duplicate local evaluation are also important regression signals.
