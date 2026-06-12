# Research: sources/rust/compiler/rustc_hir/src/intravisit.rs

## Purpose

This file implements the intra-HIR visitor framework for walking HIR nodes. It defines the `Visitor` trait, nested traversal policy controls, helper extension methods for ambiguous and unambiguous type/const positions, and the default `walk_*` functions for every major HIR node kind.

The module documents three intended traversal strategies: shallow item-like iteration through HIR queries, deep visits into bodies without nested item-like structure, and full nested visits that preserve item nesting. A key invariant is that default body traversal follows execution order closely enough for analyses that depend on CFG reverse-postorder consistency at HIR node boundaries.

## Important APIs/Data Structures

- `FnKind<'a>` classifies functions visited by HIR traversal as item functions, methods, or closures. Its `header`, `constness`, and `asyncness` helpers normalize access to `FnHeader` data when it exists.
- `HirTyCtxt<'hir>` abstracts the subset of HIR map operations needed to retrieve nodes, bodies, items, trait items, impl items, and foreign items. It avoids depending directly on `TyCtxt` in this crate; the never type implementation panics because it represents the no-context visitor case.
- `nested_filter::NestedFilter` defines whether a visitor should follow inter-item nested things (`INTER`) and intra-item things such as bodies and anon consts (`INTRA`). `nested_filter::None` disables both and is the default.
- `Visitor<'v>` is the main hook trait. It provides default `visit_*` methods that delegate to matching `walk_*` functions, supports early exit/control flow through `VisitorResult`, and uses `try_visit!`, `visit_opt!`, and `walk_list!` from `rustc_ast::visit`.
- `VisitorExt<'v>` adds non-overridable `visit_ty_unambig` and `visit_const_arg_unambig` helpers so callers can visit unambiguous positions while still reusing the ambiguous visitor hooks.
- `InferKind<'hir>` tells `visit_infer` whether an inference placeholder came from a `Ty`, a `ConstArg`, or an ambiguous `GenericArg::Infer`.
- The `walk_*` functions encode default traversal for items, bodies, modules, foreign items, locals, blocks, statements, patterns, expressions, generic args, types, const args, generics, where predicates, functions, trait/impl items, bounds, paths, associated item constraints, variants, fields, labels, and inline asm.

## Control Flow

Nested traversal begins with `visit_nested_item`, `visit_nested_trait_item`, `visit_nested_impl_item`, `visit_nested_foreign_item`, and `visit_nested_body`. These functions only retrieve and recurse into out-of-line HIR when the associated `NestedFilter` consts permit it, using `maybe_tcx()` to fetch the target node or body.

Normal `visit_*` methods are shallow hooks by default: each delegates to a `walk_*` routine. Consumers can override any method to inspect, replace, short-circuit, or suppress traversal. The result type can be `()` or a control-flow type, and `try_visit!` propagates early termination.

`walk_item` dispatches over every `ItemKind` and explicitly decides which children to visit. It visits identifiers, generics, signatures, type references, nested bodies, module item ids, trait item refs, impl item refs, and bounds according to the item shape. `walk_body` visits parameters before the body expression.

`walk_expr` is one of the most important algorithms. It visits the expression's `HirId`, then dispatches on `ExprKind`. The ordering is intentionally semantic: local initializers are visited before local pattern ids, assignment right-hand sides are visited before left-hand sides, condition expressions precede blocks/arms, and closure expressions visit bound params and then route through `visit_fn`.

Type and const traversal handles ambiguous/unambiguous marker positions. `walk_unambig_ty` attempts `try_as_ambig_ty`; if the type is an inference placeholder that cannot be represented as ambiguous, it invokes `visit_infer`. `walk_unambig_const_arg` does the equivalent for const args. `walk_generic_arg` routes `GenericArg::Infer` through `visit_infer` with `InferKind::Ambig`.

Path and bound traversal are decomposed through `walk_qpath`, `walk_path`, `walk_path_segment`, `walk_generic_args`, `walk_assoc_item_constraint`, `walk_param_bound`, and `walk_poly_trait_ref`, so visitors can hook identifiers, ids, generic parameters, constraints, and trait refs at the appropriate level.

## Dependencies

The file imports all HIR node definitions with `use crate::hir::*`, making it tightly coupled to `hir.rs`. It also depends on `rustc_ast::visit` for visitor result plumbing and list/option traversal macros, `rustc_ast::Label`, and `rustc_span` for `LocalDefId`, `Ident`, `Span`, and `Symbol`.

It intentionally avoids directly importing `TyCtxt`. Instead, `HirTyCtxt` is implemented elsewhere for the real compiler type context and locally for `!` as the no-context sentinel.

## Integration Points

Compiler analyses implement `Visitor` to walk HIR while overriding relevant hooks such as `visit_expr`, `visit_ty`, `visit_lifetime`, `visit_item`, or `visit_fn`. The module-level docs point users toward HIR query iteration for shallow visits, `nested_filter::OnlyBodies` or equivalent for dependency-friendly body walks, and `nested_filter::All` for full nesting-sensitive traversals.

`hir.rs` depends back on this module for `FnKind`, `VisitorExt`, and `HirTyCtxt`. In particular, HIR node helper code can run visitors over local subtrees and can ask a `HirTyCtxt` for body spans.

The visitor's use of destructuring is an intentional maintenance integration: when fields are added to HIR structs/enums, many `walk_*` functions should fail to compile until traversal behavior is audited.

Nested item methods integrate with out-of-line owner storage. HIR modules, statements, trait items, impl items, foreign items, anon consts, inline consts, and bodies often contain ids rather than inline nodes, so traversal correctness depends on the selected `NestedFilter` and `maybe_tcx` implementation.

## Risks

- Default traversal order is a semantic contract for analyses such as coroutine inference and HIR borrow checking. Reordering visits in locals, assignments, blocks, matches, or closures can create analysis regressions even if all nodes are still visited.
- Choosing the wrong nested filter can either miss relevant nodes or accidentally walk nested owners in a way that is bad for incremental dependency tracking.
- New HIR variants must be added to the corresponding `walk_*` matches. Some destructuring helps force this, but visitors that override methods without delegating can still miss new children.
- Ambiguous/unambiguous type and const handling is subtle. Visitors that care about `_` placeholders must override `visit_infer`; relying only on `visit_ty` or `visit_const_arg` can miss inference placeholders in unambiguous positions.
- `maybe_tcx` panics by default. Any visitor enabling nested traversal must provide it or override nested visit methods manually.
- The `HirTyCtxt` implementation for `!` is unreachable by design; accidentally calling nested traversal under `nested_filter::None` assumptions can panic.

## Test/Build Signals

- Successful compilation against `hir.rs` is a strong signal because `walk_*` functions destructure many HIR structs and enum variants.
- The `hir/tests.rs` layout tests indirectly support this visitor module by validating the ambiguous/unambiguous type and const representations that `VisitorExt` and `InferKind` rely on.
- Behavioral validation usually comes from downstream rustc tests and analyses that depend on visitor order, such as body walks, lint passes, coroutine handling, type checking support, and HIR borrow checking.
- For focused changes, a `rustc_hir` crate build plus relevant compiler UI tests is more meaningful than isolated unit tests, because most visitor regressions surface in consumers that implement `Visitor`.
