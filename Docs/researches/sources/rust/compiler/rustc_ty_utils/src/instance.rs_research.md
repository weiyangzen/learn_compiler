# Research: sources/rust/compiler/rustc_ty_utils/src/instance.rs

## Purpose

`instance.rs` resolves a definition id plus generic arguments into the concrete `Instance` that codegen or MIR consumers should use. It handles free items, intrinsics, drop glue, async drop glue, associated items, built-in trait shims, vtable entries, and callable shims.

## Important APIs and Data Structures

- `provide` installs `resolve_instance_raw`.
- `resolve_instance_raw` is the query entry for `PseudoCanonicalInput<(DefId, GenericArgsRef)>`.
- `resolve_associated_item` selects an impl candidate and maps a trait item to a concrete impl item or shim.
- Key outputs are `Instance { def: InstanceKind, args }` and `Option<Instance>`.
- It matches `ImplSource`, `BuiltinImplSource`, `LangItem`, `ClosureKind`, `CodegenObligationError`, and `TypingMode`.

## Control Flow

Resolution first separates associated items from ordinary items. Ordinary items become intrinsics, drop glue, async drop glue constructors/bodies, or plain `InstanceKind::Item`. Drop resolution consults `needs_drop` or `needs_async_drop` and only creates typed drop glue for supported aggregate/dynamic types.

Associated-item resolution builds a trait ref from receiver args and asks `codegen_select_candidate`. User-defined impls are translated through the trait ancestor graph, filtered for specialization eligibility, normalized in post-analysis mode, rebased onto impl args, and checked for argument compatibility and impl-item comparison. Built-in object impls either call final methods directly or create `Virtual` instances from vtable slots. Other built-ins produce clone, fn-pointer, closure, coroutine-closure, async-call, transmute, field-offset, or coroutine item shims.

## Dependencies

The module depends on trait selection (`codegen_select_candidate`, `translate_args`, `ImplSource`), inference contexts, language items, type normalization, instance kinds from `rustc_middle::ty`, and diagnostics from `crate::errors`.

## Integration Points

The provider is used by monomorphization, MIR optimization, inlining, const evaluation, and codegen paths that need to know whether a call resolves to an item body, shim, virtual call, or no concrete instance yet.

## Risks

Specialization is guarded by typing mode and monomorphization checks; resolving too early can pick a default that later gets overridden. Built-in and user-defined `dyn Trait` overlap is deliberately treated as ambiguity in polymorphic contexts. Drop-glue support must stay aligned with type kinds that can actually have generated drop shims. Incorrect arg rebasing or missing `compare_impl_item` checks can lead to ICEs later in CTFE or codegen.

## Test and Build Signals

Signals include passing trait specialization, object dispatch, closure call, async closure, fn pointer, clone shim, transmute trait, drop glue, and async drop tests. Debug builds should not trip assertions about inference variables, incompatible args, missing impl item values, or unsupported built-in associated items.
