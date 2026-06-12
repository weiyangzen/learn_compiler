# Research: sources/rust/compiler/rustc_target/src/spec/mod.rs

## Purpose
`sources/rust/compiler/rustc_target/src/spec/mod.rs` is the central target-specification module for `rustc_target`. It defines the public `Target` and `TargetOptions` data model, the enums and bitflags used by target JSON and built-in target files, the built-in target registry, target lookup/search behavior, consistency validation, JSON round-trip support, and helper APIs used by codegen/linking logic.

## Important APIs/Data Structures
- `Target` is the required target record: `llvm_target`, `metadata`, `pointer_width`, `arch`, `data_layout`, and `options`.
- `TargetMetadata` carries documentation/release metadata: `description`, `tier`, `host_tools`, and `std`.
- `TargetOptions` holds the large optional surface for OS/env/ABI names, linker flavor and args, object/link behavior, CPU/features, relocation, atomics, panic strategy, sanitizer support, debuginfo, stack probes, CRT behavior, symbol/export policy, and backend-specific knobs.
- `LinkerFlavor`, `LinkerFlavorCli`, `Cc`, `Lld`, and `LldFlavor` model linker command-line families and bridge stable legacy CLI names to internal linker behavior.
- `LinkSelfContainedDefault`, `LinkSelfContainedComponents`, and `LinkerFeatures` model self-contained linking and feature-level linker capabilities.
- Target-spec enums from `crate::target_spec_enum!` include `Arch`, `Os`, `Env`, `CfgAbi`, `LlvmAbi`, `PanicStrategy`, `RelocModel`, `CodeModel`, `FloatAbi`, `RustcAbi`, `TlsModel`, `LinkOutputKind`, `DebuginfoKind`, `SplitDebuginfo`, `FramePointer`, `StackProtector`, and `BinaryFormat`.
- `SanitizerSet` and `LinkSelfContainedComponents` are bitflags with string parsing/serialization helpers.
- `TargetTuple` represents either a named target tuple or the contents of a custom JSON target file while deliberately excluding the rustdoc path from equality, hashing, and encoding.

## Control Flow
- Module initialization declares submodules (`abi_map`, `base`, `json`, `crt_objects`) and re-exports key helpers such as `AbiMap`, Apple base support, AVR architecture support, and JSON schema generation.
- The `supported_targets!` macro defines the `targets` submodule, `TARGETS`, `load_builtin`, `load_all_builtins`, and one generated unit test per built-in target module.
- `Target::search` first accepts built-in tuple names, then searches `RUST_TARGET_PATH`, then falls back to `sysroot/lib/rustlib/<tuple>/target.json`, and separately handles direct JSON target contents behind `-Zunstable-options`.
- `Target::parse_data_layout` parses the LLVM data layout and checks endianness and pointer width against the `Target`, then derives the C enum minimum integer size.
- `Target::check_consistency` enforces internal invariants for built-in and JSON targets: platform flags, linker flavor compatibility, link-argument flavor consistency, dynamic-linking/PIC relationships, CRT-static rules, ABI flag coherence, and target-feature syntax/ABI constraints.
- Linker flavor conversion flows through `from_cli_json`, `to_cli`, `to_cli_counterpart`, hint inference from CLI/linker names, compatibility checks, and lld/cc feature predicates.
- `TargetOptions::update_from_cli` and `update_to_cli` translate between legacy JSON/CLI link-argument maps and normalized internal `LinkArgs` keyed by `LinkerFlavor`.
- `Target::object_architecture`, `small_data_threshold_support`, `supports_c_variadic_definitions`, atomic-width accessors, and `vendor_symbol` provide derived facts consumed elsewhere by the compiler.

## Dependencies
- Uses `rustc_abi` for ABI-facing types such as `Endian`, `CanonAbi`, `ExternAbi`, `TargetDataLayout`, `Align`, `Integer`, and `Size`.
- Uses `rustc_data_structures` for `FxHashSet`/`FxIndexSet`, `rustc_span` symbols for diagnostic/cfg-oriented names, `rustc_serialize` and rustc macros for encoding/decoding/stable hashing, and `serde_json`/`schemars` for target JSON handling.
- Depends on local `crate::json::{Json, ToJson}`, `crate::spec::crt_objects::CrtObjects`, `abi_map`, `base`, and the generated target modules under `spec/targets`.
- Uses filesystem and path APIs plus `rustc_fs_util::try_canonicalize` for `TargetTuple::from_path` and `Target::search`.
- Uses `object` crate architecture/binary-format enums when mapping targets to object-file metadata.

## Integration Points
- Built-in target leaf files return `Target` values that are registered by `supported_targets!`; the listed target files in this work item are a subset of that registry.
- `rustc --target=<tuple>` ultimately relies on `Target::search` to resolve built-ins and custom JSON target specs.
- Codegen, linking, cfg evaluation, sanitizer validation, debuginfo handling, object emission, and ABI checks depend on the `Target`/`TargetOptions` facts defined here.
- JSON target specs integrate through `Target::from_json`, `ToJson`, `JsonSchema`, CLI compatibility fields, and `TargetWarnings` for unused JSON fields.
- Generated unit tests use `target().test_target()` for every registered built-in target, making this module the validation gate for target-file changes.

## Risks
- The module encodes many invariants across independent fields; small target-file changes can break assumptions in linker selection, dynamic linking, ABI/cfg reporting, object format, or data-layout parsing.
- `TargetOptions` defaults are intentionally minimal and not necessarily a valid hosted target; target files and base helpers must set all platform-specific behavior explicitly.
- Linker flavor legacy compatibility is subtle: JSON/CLI forms, lld variants, cc wrapping, and duplicated argument maps must remain normalized or target JSON round trips can fail.
- Built-in targets may not use `Other` variants for `Arch`, `Os`, `Env`, `CfgAbi`, or `LlvmAbi`; adding a new built-in platform usually requires extending enums here.
- ABI consistency checks for ARM, AArch64, RISC-V, PowerPC, MIPS, LoongArch, x86, and s390x are intentionally strict; changing `cfg_abi`, `llvm_abiname`, `llvm_floatabi`, or `rustc_abi` requires matching the architecture-specific rules.
- The built-in target list is large and macro-generated, so tuple/module mismatches affect both user target lookup and generated tests.

## Test/Build Signals
- `supported_targets!` emits one test per built-in target module; each constructs the target, runs `check_consistency(TargetKind::Builtin)`, and validates JSON serialize/deserialize round-trip behavior.
- `Target::parse_data_layout` returns structured `TargetDataLayoutError` for endian/pointer/data-layout mismatches and is a direct build/runtime signal for invalid target specs.
- `Target::search` exposes error strings for missing targets, unstable custom target use, file-read failures, and JSON parsing failures.
- Successful compilation of `rustc_target` validates enum, bitflag, schema, and serialization glue; full confidence comes from the generated target tests and any compiler tests that exercise `--target` loading/linking behavior.
