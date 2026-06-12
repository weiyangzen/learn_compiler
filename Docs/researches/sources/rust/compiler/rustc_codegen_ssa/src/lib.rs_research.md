# Research: sources/rust/compiler/rustc_codegen_ssa/src/lib.rs

## Purpose

`lib.rs` is the crate root for backend-neutral codegen support shared by LLVM and other rustc codegen backends. It declares public modules, defines common codegen artifact data structures, stores crate/link metadata that must survive beyond `TyCtxt`, and implements `.rlink` serialization for link-only workflows.

## Important APIs and Data Structures

- Public modules include `assert_module_sources`, `back`, `base`, `codegen_attrs`, `common`, `debuginfo`, `errors`, `meth`, `mir`, `mono_item`, `size_of_val`, `target_features`, and `traits`.
- `ModuleCodegen<M>` carries a backend module plus a name, `ModuleKind`, and optional ThinLTO buffer.
- `CompiledModule` records paths for object, DWARF object, bitcode, assembly, and LLVM IR outputs.
- `CachedModuleCodegen` points to an incremental `WorkProduct`.
- `ModuleKind` distinguishes regular modules from allocator modules.
- `MemFlags`, `RetagInfo`, and `RetagFlags` carry backend-neutral memory and retag metadata.
- `NativeLib` is an encodable subset of `rustc_session::cstore::NativeLib`.
- `CrateInfo` snapshots target, crate type, exported/linked symbols, native libraries, dependency formats, debugger visualizers, LTO inputs, and lint level specs.
- `TargetConfig` records target-feature cfg values and f16/f128 reliability flags.
- `CompiledModules` groups regular and allocator compiled modules.
- `CodegenError` describes `.rlink` decoding failures.
- `CodegenLintLevelSpecs` stores lint levels needed without `TyCtxt`.

## Control Flow

`ModuleCodegen::into_compiled_module` converts requested emission booleans and output naming rules into a `CompiledModule` with temporary artifact paths. `CompiledModule::for_each_output` iterates over emitted artifact paths with their `OutputType`.

`provide` installs query providers from symbol export, base, target features, and codegen attributes, and supplies an empty default for `global_backend_features`.

`CompiledModules::serialize_rlink` writes a magic header, fixed big-endian version, rustc cfg version, compiled modules, crate info, metadata, and output filenames. `deserialize_rlink` validates magic, version length, version value, decoder creation, and rustc version before decoding the payload.

`CodegenLintLevelSpecs::from_tcx` captures `LINKER_MESSAGES` and `LINKER_INFO` lint levels at the crate root for later link-only diagnostics.

## Dependencies

The crate root depends on rustc serialization, metadata, session configuration, lint definitions, dependency graph work products, HIR attributes, crate source metadata, and target/link-related structures. It is the central place where backend-neutral structs are made encodable/decodable for incremental and link-only paths.

## Integration Points

`base.rs` constructs `CrateInfo` and `ModuleCodegen` values. `back::write` and link modules consume `CompiledModule`, `CompiledModules`, `CrateInfo`, and cached module metadata. External codegen backends implement the traits exposed by `traits` and reuse these shared containers. The `.rlink` format supports `-Z link-only` by persisting enough codegen state to run linking without a live type context.

## Risks

The `.rlink` format is intentionally simple but version-sensitive; changing encoded structures without version handling can make link-only artifacts unreadable. `CrateInfo` contains `CrateNum` identifiers that are only meaningful inside its captured maps, so consumers must not reinterpret them through a different `TyCtxt`. `NativeLib` intentionally omits fields that cannot be encoded, so adding downstream assumptions about missing metadata would be risky.

## Test and Build Signals

Signals include `-Z link-only` tests, incremental and LTO builds, backend integration builds, serialization/deserialization failure tests for malformed `.rlink` data, and linker lint-level tests. Non-LLVM backends are useful integration signals because they rely on this crate's backend-neutral boundary.
