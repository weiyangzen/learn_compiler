# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/lib.rs

## Purpose
This crate root defines the public surface of `hir-ty`, wires in rustc-derived crates, declares modules, re-exports key type-system APIs, and provides shared utility types/functions used across inference, lowering, const evaluation, display, and consumers in `hir`.

## Important APIs/data structures
- Public module exports include `autoderef`, `consteval`, `db`, `diagnostics`, `display`, `drop`, `dyn_compatibility`, `lang_items`, `layout`, `method_resolution`, `mir`, `primitive`, `solver_errors`, `traits`, and `upvars`.
- Re-exports expose inference results/diagnostics, `could_unify`, coercion helpers, lowering types/diagnostics, interner DB attachment helpers, target-feature utilities, and trait environment helpers.
- `closure_analysis` re-exports capture analysis types for external users.
- `MemoryMap` and `ComplexMemoryMap` preserve const-eval memory and vtable references.
- `ImplTraitId`, `Span`, and `InferBodyId` are shared identity/location enums.
- Utility functions include `replace_errors_with_variables`, `associated_type_shorthand_candidates`, `callable_sig_from_fn_trait`, `collect_params`, `known_const_to_ast`, and `setup_tracing`.

## Control flow
Most of the file is declarative module setup and re-exporting. `replace_errors_with_variables` folds a type-like value, replacing error types/consts/regions with canonical bound variables while rejecting inference or out-of-scope bound variables. `associated_type_shorthand_candidates` inspects the current param environment and supertraits to offer `T::Assoc` candidates. `callable_sig_from_fn_trait` probes `Fn`, then `FnMut`, then `FnOnce`, resolves tupled arguments and `FnOnce::Output`, and builds a `PolyFnSig`. `MemoryMap` utilities transform or read stored const-eval bytes. `InferBodyId` routes body identity to module, resolver, expression store owner, generic def, function/variant accessors, and root expression lookup.

## Dependencies
The root depends on `hir_def`, `hir_expand`, `syntax`, MIR types, rustc type/ABI crates, index maps/hash maps, the local `next_solver`, inference, lowering, traits, utils, and DB modules. It conditionally includes `test_db` and `tests`.

## Integration points
This file is the facade consumed by other rust-analyzer crates. It joins lowering, solver, inference, layout, MIR, const eval, and display APIs under one crate root. `Span` is shared by obligations and inference diagnostics. `InferBodyId` lets inference uniformly handle regular bodies and anonymous consts. DB attachment helpers are re-exported so callers can safely use interned solver values with a current database.

## Risks
As a facade, accidental re-export changes can break downstream crates. `replace_errors_with_variables` panics in debug paths when unexpected inference or escaping bound variables are present, so callers must only canonicalize finalized values. `callable_sig_from_fn_trait` relies on obligation solving and lang items being available; missing `Fn*` or `Output` lang items produce `None`.

## Test/build signals
There are no direct tests in this file beyond crate tests behind `#[cfg(test)]`. Build signals are broad because every module declaration and re-export must stay consistent. Inference, trait, display, const-eval, MIR, and layout tests indirectly exercise the utility functions and shared identity types.
