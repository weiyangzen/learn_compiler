# Research: sources/rust/compiler/rustc_middle/src/ty/instance.rs

## Purpose

`instance.rs` represents concrete callable or const/static instances after generic substitution and trait resolution. It is the bridge between type-level definitions and the specific MIR or shim body that codegen, const evaluation, vtables, closure calls, coroutine calls, and drop glue should use.

## Important APIs and Data Structures

- `Instance<'tcx>` pairs an `InstanceKind<'tcx>` with `GenericArgsRef<'tcx>`.
- `InstanceKind<'tcx>` distinguishes direct items, intrinsics, vtable shims, reify shims, fn-pointer shims, virtual calls, closure/coroutine shims, thread-local shims, drop glue, clone shims, fn pointer address shims, and async drop shims.
- `ReifyReason` separates fn-pointer reification from vtable reification for KCFI-sensitive codegen.
- Resolution APIs include `try_resolve`, `expect_resolve`, `resolve_for_fn_ptr`, `expect_resolve_for_vtable`, `resolve_closure`, `resolve_drop_glue`, and async-drop-specific helpers.
- MIR instantiation APIs include `instantiate_mir`, `instantiate_mir_and_normalize_erasing_regions`, and `try_instantiate_mir_and_normalize_erasing_regions`.

## Control Flow

Resolution starts from a `DefId` and generic arguments. `try_resolve` validates the definition kind, checks the type length limit when requested, erases regions in the query input, and delegates to `resolve_instance_raw`. `expect_resolve` upgrades unresolved or erroneous results into fatal diagnostics or span bugs. `resolve_for_fn_ptr` and `expect_resolve_for_vtable` wrap resolved instances in `ReifyShim` or `VTableShim` when ABI, `#[track_caller]`, virtual dispatch, closure-like calls, or KCFI require an adapter.

Closure resolution compares the actual closure kind with the requested trait closure kind and creates `ClosureOnceShim` when `Fn` or `FnMut` must satisfy `FnOnce`. Coroutine trait dispatch maps `Future::poll`, `Iterator::next`, `AsyncIterator::poll_next`, or `Coroutine::resume` back to the coroutine body, a by-move coroutine body, async-drop glue, or a default trait method. MIR instantiation then decides whether the body is still polymorphic; many generated shims already contain instantiated types and therefore use identity instantiation plus normalization.

## Dependencies

The file depends on `TyCtxt`, `GenericArgs`, `TypingEnv`, `EarlyBinder`, normalization errors, HIR `DefKind`, lang items, codegen function attributes, type visitors/folders, region erasure, `FxHashMap` caching for type length, and query outputs such as upstream monomorphizations and resolved instances.

## Integration Points

`Instance` is re-exported by `ty::mod.rs` and consumed by MIR lookup, codegen, const evaluation, vtable construction, fn ABI calculation, drop glue construction, and coroutine lowering. `InstanceKind::def_id` and `def_id_if_not_guaranteed_local_codegen` feed codegen ownership decisions. `upstream_monomorphization` integrates with `-Zshare-generics`, metadata-provided monomorphizations, and compiler-builtins restrictions.

## Risks

Shim selection is ABI-sensitive. Incorrect `ReifyShim` insertion can break `#[track_caller]`, KCFI type IDs, function pointer creation, or vtable entries. Misclassifying whether a shim has a polymorphic MIR body can instantiate the wrong generics. The type length guard prevents exponential monomorphization hangs; bypassing it can severely affect compile time. Async drop and coroutine resolution have nested coroutine cases that can easily route to the wrong poll body.

## Test and Build Signals

Signals include tests for trait method dispatch, closure `Fn`/`FnMut`/`FnOnce` adapters, `#[track_caller]` function pointers and vtables, KCFI builds, virtual call reification, generic sharing, drop glue, clone shims, fn pointer address shims, and async drop of nested coroutines. Build failures around `InstanceKind` exhaustiveness are expected when adding variants and help catch missing MIR/codegen integration.
