# Research: sources/rustc_codegen_gcc/src/lib.rs

## Purpose

This is the root of the hot-plugged `rustc_codegen_gcc` backend. It declares backend modules, exports the `__rustc_codegen_backend` entry point, loads libgccjit, implements rustc's backend traits, and maps session target and optimization settings into GCC codegen state.

## Important APIs and Data Structures

Important structures are `GccCodegenBackend`, `LockedTargetInfo`, fallback `TargetInfo`, `GccContext`, `SyncContext`, `LtoMode`, and `PrintOnPanic`. Key trait implementations are `CodegenBackend`, `ExtraBackendMethods`, and `WriteBackendMethods`; helper APIs include `load_libgccjit_if_needed`, `to_gcc_opt_level`, and `target_config`.

## Control Flow

Initialization searches sysroot paths for the target libgccjit, loads it once, initializes target feature information, probes fallback 128-bit integer support, and records LTO support. Rustc then calls backend trait methods to provide queries, codegen crates/CGUs/allocators, join codegen, optimize modules, run fat LTO, and write compiled modules.

## Dependencies

It depends on rustc private crates, `gccjit`, `tempfile`, rustc_codegen_ssa backend traits, target feature utilities, and backend-local modules such as `base`, `allocator`, `back::lto`, `back::write`, and `gcc_util`.

## Integration Points

This file is the integration point rustc loads through `-Zcodegen-backend=...`. It connects the backend to rustc sessions, target specifications, module codegen, allocator generation, fat LTO, target feature cfgs, and all tests that invoke `y` or `lang_tester` with the GCC backend.

## Risks

Risks include failing to locate the correct libgccjit in unusual sysroots, stale target feature reporting, unsupported ThinLTO paths, unsafe `Sync` wrapping of GCC contexts while parallel compilation is disabled, and divergence between `master` and non-`master` feature behavior.

## Test and Build Signals

Build signals are successful backend crate compilation, loading via rustc with `-Zcodegen-backend`, `target_config` feature behavior in target-feature tests, fat LTO smoke tests, and failures in run-make/UI lists related to LTO, target features, or panic/unwind codegen.
