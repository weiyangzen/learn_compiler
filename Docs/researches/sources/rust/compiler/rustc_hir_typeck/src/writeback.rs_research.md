# Research: sources/rust/compiler/rustc_hir_typeck/src/writeback.rs

## Purpose

`writeback.rs` finalizes HIR type-checking results by resolving inference variables and copying the function-local mutable `FnCtxt` results into an arena-allocated `ty::TypeckResults`. During inference, many result tables contain unresolved inference variables; this pass walks the HIR and all auxiliary type-checking tables, resolves those variables, erases free regions where appropriate, normalizes selected terms, and records final data for downstream compiler phases.

It also performs a few late cleanups that depend on known final types, such as removing overloaded-operator metadata for scalar builtins and rewriting builtin indexing adjustments.

## Important APIs/data structures

- `FnCtxt::resolve_type_vars_in_body` is the entry point. It creates a `WritebackCx`, visits HIR nodes and side tables, and returns an allocated `TypeckResults`.
- `WritebackCx<'cx, 'tcx>` owns the output `ty::TypeckResults`, references the source `FnCtxt`, and tracks the body plus the `rustc_dump_user_args` test hook.
- The `Visitor` implementation handles expressions, patterns, locals, inline consts, type nodes, and `_` inference nodes.
- `visit_min_capture_map`, `visit_fake_reads_map`, `visit_closures`, and `eval_closure_size` finalize data produced by `upvar.rs`.
- `Resolver` is a `TypeFolder` that resolves type and const inference variables, erases regions, optionally deeply normalizes in the next solver, and records nested coroutine goals.
- `EagerlyNormalizeConsts` handles generic const expression normalization.
- `HasRecursiveOpaque` detects hidden opaque types that recursively name themselves.

## Control flow

`resolve_type_vars_in_body` first visits parameter nodes and selected owner-level nodes for constants, statics, and global asm. It then walks the body and processes side tables: min captures, closure size data, fake reads, closure kind origins, liberated signatures, FRU field types, opaque types, casts, user-provided types and signatures, coroutine interior predicates, transmute checks, `offset_of` data, and potentially region-dependent goals.

During HIR walking, `visit_node_id` moves type-dependent definitions, resolves adjustments, resolves node types, and resolves generic args. Pattern visiting records binding modes, Rust 2024 migration pattern state, skipped ref patterns, and pattern adjustments. Local visiting writes resolved local variable types.

`resolve` calls `FnCtxt::resolve_vars_if_possible`, folds the value through `Resolver`, processes nested goals from coroutine normalization, asserts that no inference variables remain, and marks the output as tainted if an error type was introduced. `Resolver::handle_term` performs next-solver deep normalization when enabled, reports `E0282` inference failures for remaining non-region inference variables, erases non-bound regions, and normalizes consts under `generic_const_exprs`.

## Dependencies

The module depends on HIR visitors and node types from `rustc_hir`, type folding/visiting and `TypeckResults` from `rustc_middle::ty`, adjustment types, trait solving APIs from `rustc_trait_selection`, opaque type validation, and diagnostics for inference failures and recursive opaque errors.

It depends on `FnCtxt` for all source maps of provisional type-checking state: node types, local types, adjustments, deferred checks, opaque type storage, solver mode, error state, parameter environment, and diagnostic contexts.

## Integration points

`writeback.rs` is the bridge between inference-time type checking and downstream consumers such as THIR/MIR construction, borrow checking, lints, and incremental hashing. It finalizes data emitted by closure capture analysis in `upvar.rs`, hidden opaque type inference, coroutine stalled predicates, deferred transmute checks, user-provided type annotations, and type-dependent method/path resolutions.

The `rustc_dump_user_args` attribute is an internal test integration that emits deterministic diagnostics for user argument tables.

## Risks

The main invariant is that finalized `TypeckResults` must not contain inference variables, placeholders, or free regions where prohibited. Violations can cause downstream ICEs or misleading diagnostics. Deep normalization in the next solver is deliberately disabled for predicates because the file documents that normalizing predicates in writeback is not generally sound.

Opaque type writeback is high risk: hidden type entries are cloned or moved depending on solver mode, checked for defining-use args, remapped to declaration params, merged across duplicates, and scanned for recursion. The scalar operator and builtin index cleanup is also delicate because it mutates type-dependent definitions and adjustment stacks after final types are known.

## Test/build signals

Useful signals include no delayed bugs about unresolved inference variables, stable `TypeckResults` dumps under debug tracing, UI tests using `rustc_dump_user_args`, opaque type recursion diagnostics (`E0720`), and closure/upvar tests that verify min captures survive writeback. A successful build should reach the final `assert!(!value.has_infer())` paths without triggering inference failure diagnostics except in intended error tests.
