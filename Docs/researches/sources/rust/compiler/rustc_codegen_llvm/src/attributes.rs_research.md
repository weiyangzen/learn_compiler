# Research: sources/rust/compiler/rustc_codegen_llvm/src/attributes.rs

## Purpose

`attributes.rs` constructs and applies LLVM function, argument, return-value, and call-site attributes from Rust codegen attributes, session options, target configuration, sanitizer settings, and target features. It is the backend's central mapping layer between rustc semantic metadata and LLVM optimization/codegen annotations.

## Important APIs and Data Structures

- `apply_to_llfn` and `apply_to_callsite` attach attribute slices to LLVM functions or call sites.
- `has_string_attr` and `remove_string_attr_from_llfn` query and remove string attributes used by later pipeline stages.
- `sanitize_attrs` maps enabled sanitizers and per-function sanitizer disables into LLVM sanitizer attributes.
- `uwtable_attr`, `frame_pointer_type_attr`, `target_cpu_attr`, `tune_cpu_attr`, `target_features_attr`, `non_lazy_bind_attr`, and `default_optimisation_attrs` expose reusable attribute builders.
- `llfn_attrs_from_instance` is the composite function that applies most function-level attributes for a codegen instance.
- Internal helpers cover inlining, patchable function entries, function return thunks, instrumentation, jump tables, stack probes, stack protectors, packed S390x stack, allocator metadata, and wasm import module/name attributes.

## Control Flow

Small helpers first translate individual concerns into optional LLVM attributes. `llfn_attrs_from_instance` gathers these into a `SmallVec`, starting with optimization attributes from `#[optimize]` and session optimization level. If an instance is available, it reconciles `#[inline]`, `requires_inline`, and `optnone` requirements. It then appends unwind-table, sample profile, frame pointer, return thunk, mcount/XRay, jump-table, stack-probe, and stack-protector attributes.

Flag-specific branches add no-builtins, offload-kernel, cold, memory-effect, branch-protection, sanitizer, allocator/reallocator/deallocator, alignment, packed-stack, patchable-function-entry, target CPU, tune CPU, target features, instruction-set features, and wasm import metadata. Some attributes are applied directly to arguments or return values rather than included in the function attribute vector, such as `alloc-align`, `allocated-pointer`, and `noalias`.

## Dependencies

The file depends on `CodegenFnAttrs`, `CodegenFnAttrFlags`, sanitizer and target feature data from `rustc_middle`, frontend attributes from `rustc_hir::attrs`, target descriptions from `rustc_target::spec`, symbol mangling for internal allocation/probestack symbols, and LLVM attribute constructors from `crate::llvm`. It also uses `llvm_util` for CPU and feature conversion and emits diagnostics for memtag without MTE and invalid S390x packed-stack/backchain combinations.

## Integration Points

Function declaration and definition code calls this module when materializing LLVM functions. `base.rs` uses `sanitize_attrs` for the generated entry wrapper. `back/write.rs` queries/removes the `offload-kernel` string attribute during GPU offload rewriting. ThinLTO integration depends on `target-cpu` and `target-features` being present so LLVM can reason about cross-module inlining compatibility.

## Risks

Attribute interactions are subtle: `optnone` requires noinline, naked functions must not receive sanitizer attributes, stack probes are intentionally skipped under ASan/TSan and PGO generation, and allocator attributes target specific argument indexes. Target-feature conversion must filter and format LLVM feature names correctly. Missing `target-cpu` can reduce ThinLTO interoperability with Clang-generated modules, while incorrect sanitizer or branch-protection attributes can produce unsupported or unsafe code.

## Test and Build Signals

Signals include LLVM IR tests for expected attributes under `#[inline]`, `#[cold]`, sanitizer options, `-C target-feature`, `-C target-cpu`, stack protector/probestack options, wasm imports, allocation functions, and branch protection. Build coverage should include targets with special paths such as AArch64 memtag/branch protection, S390x packed stack, wasm imports, AMDGPU noinline behavior, and ThinLTO cross-language inlining scenarios.
