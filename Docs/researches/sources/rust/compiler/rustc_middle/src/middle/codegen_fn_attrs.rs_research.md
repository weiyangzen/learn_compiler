# Research: sources/rust/compiler/rustc_middle/src/middle/codegen_fn_attrs.rs

## Purpose
This file stores code-generation attributes attached to functions and statics and provides logic to adjust those attributes for specific monomorphized `InstanceKind`s.

## Important APIs/Data Structures
`TyCtxt::codegen_instance_attrs` returns borrowed or cloned `CodegenFnAttrs` for an instance after stripping attributes that are invalid for shims. `CodegenFnAttrs` stores inline/optimize settings, symbol naming and aliases, target features, linkage, sections, sanitizer settings, instruction set, alignment, patchable-entry data, Objective-C metadata, and flags. `TargetFeatureKind`, `TargetFeature`, `PatchableFunctionEntry`, `CodegenFnAttrFlags`, and `SanitizerFnAttrs` model specialized subfields. `CodegenFnAttrs::new`, `EMPTY`, and `contains_extern_indicator` are core helpers.

## Control Flow
`codegen_instance_attrs` begins from `tcx.codegen_fn_attrs(def_id)`. It removes `NAKED` from non-item instances, then for `ReifyShim` instances with `TRACK_CALLER` removes symbol-changing attributes such as `NO_MANGLE`, `RUSTC_STD_INTERNAL_SYMBOL`, externally implementable markers, and explicit symbol names. `contains_extern_indicator` excludes foreign items, then checks flags, explicit symbol names, and non-internal linkage to decide whether a symbol should be considered externally visible.

## Dependencies
The module depends on HIR parsed attributes (`InlineAttr`, `OptimizeAttr`, `InstructionSetAttr`, `Linkage`, `RtsanSetting`), target sanitizer sets, ABI alignment, monomorphization visibility, and `crate::ty::{TyCtxt, InstanceKind}`.

## Integration Points
Codegen backends, symbol export collection, linker decisions, LTO, sanitizer instrumentation, and target-feature handling consume these attributes. The shim-stripping logic integrates with `#[track_caller]` and reification so generated wrappers do not collide with user symbols.

## Risks
Symbol-affecting attributes on shims can produce duplicate symbols. `contains_extern_indicator` must remain aligned with unused-attribute lint logic. New flags must fit in the `u32` bitset and be considered by export/linkage consumers. Sanitizer and target-feature semantics are target-sensitive.

## Test/Build Signals
Encoding and stable-hashing derives validate query storage. Codegen tests should cover `#[naked]` shims, `#[track_caller]` reify shims, `#[no_mangle]`, `#[export_name]`, `#[linkage]`, sanitizer disabling, patchable entries, and target-feature propagation. Link tests catch symbol collision regressions.
