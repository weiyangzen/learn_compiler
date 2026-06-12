# Research: sources/rust/compiler/rustc_codegen_cranelift/src/lib.rs

## Purpose
This file is the crate root and rustc plugin entry point for `rustc_codegen_cranelift`. It wires feature gates, imports rustc-private crates, declares backend modules, exposes the shared prelude, and implements the `CodegenBackend` trait.

## Important APIs/Data Structures
`CraneliftCodegenBackend` stores `BackendConfig` in a `OnceCell`. Its `CodegenBackend` implementation provides `name`, `init`, `target_config`, `print_version`, `has_mnemonic`, `target_cpu`, `codegen_crate`, and `join_codegen`. Helper APIs include `enable_verifier`, `target_triple`, `build_isa`, and the exported `__rustc_codegen_backend`.

## Control Flow
Rustc loads `__rustc_codegen_backend`, then invokes `init` to reject unsupported coverage/LTO cases and parse backend options. `target_config` reports target features and f16/f128 reliability. `codegen_crate` dispatches to JIT or AOT, and `join_codegen` downcasts AOT state to finish compilation. `build_isa` derives Cranelift flags from rustc session options and target details.

## Dependencies
The file depends heavily on `rustc_codegen_ssa`, `rustc_session`, `rustc_middle`, `rustc_target`, `cranelift_codegen`, `target_lexicon`, and local modules such as `driver`, `config`, `abi`, `value_and_place`, `pointer`, and `debuginfo`.

## Integration Points
This is the main integration with rustc's backend loading contract. It translates rustc target/session configuration into Cranelift target ISA settings, routes codegen to AOT/JIT drivers, and centralizes names imported by internal modules through `prelude`.

## Risks
Target feature reporting is incomplete by FIXME comments, so `cfg(target_feature)` can diverge from actual backend behavior. JIT support is feature-gated and fatal when unavailable. Cranelift target CPU support is uneven outside x86_64. LTO is only warned as unsupported, which can lead to later linker failures.

## Test/Build Signals
Backend load tests should confirm the dylib exports `__rustc_codegen_backend`. Target matrix builds should cover `target_config`, `build_isa`, and verifier settings. Failures usually surface as early session fatals, target ISA construction errors, or AOT join downcast panics.
