# Research: sources/rust/compiler/rustc_codegen_gcc/src/lib.rs

## Purpose

`lib.rs` is the crate root and rustc backend entry point for rustc_codegen_gcc. It declares backend modules, wires libgccjit into rustc's `CodegenBackend`, `ExtraBackendMethods`, and `WriteBackendMethods` traits, configures target capabilities, and exposes `__rustc_codegen_backend` for dynamic loading by rustc.

## Important APIs/Data Structures

Important structures are `GccCodegenBackend`, `TargetInfo`, `LockedTargetInfo`, `GccContext`, `SyncContext`, `LtoMode`, and `PrintOnPanic`. Important APIs include `load_libgccjit_if_needed`, `new_context`, `to_gcc_opt_level`, `target_config`, and trait methods such as `init`, `codegen_crate`, `join_codegen`, `codegen_allocator`, `compile_codegen_unit`, `optimize`, and `codegen`.

## Control Flow

Initialization configures dylib loading and target information, then rustc calls `codegen_crate` to produce backend modules. Extra backend methods build allocators and compile individual CGUs. Write-backend methods wrap modules in `GccContext`, choose LTO and optimization handling, and eventually ask libgccjit to emit code. `target_config` reports atomic widths, SIMD support, and backend feature capabilities to rustc.

## Dependencies

The file depends on rustc private crates, `rustc_codegen_ssa` backend traits, `gccjit`, session/config types, target feature data, filesystem/path APIs, and all local backend modules declared at the top of the crate. Several branches are conditional on the `master` feature to follow rustc internal API changes.

## Integration Points

This is the integration surface rustc loads when `-Zcodegen-backend=...librustc_codegen_gcc.so` is used. It connects the local modules for ABI, builder, type lowering, intrinsics, allocator, debuginfo, and writing into rustc's backend lifecycle.

## Risks

Risks include ABI mismatch with the host rustc_private crates, libgccjit dynamic loading failures, incorrect target capability reporting, and incomplete LTO/write-backend behavior. Because this crate root owns feature gates and backend trait implementations, rustc API churn tends to break here first.

## Test/Build Signals

Signals include building the backend crate, loading it through rustc with `-Zcodegen-backend`, running compile/run harnesses, and checking target-specific paths such as m68k cross testing and allocator generation. Panics during backend load or `join_codegen` usually implicate this file's lifecycle wiring.
