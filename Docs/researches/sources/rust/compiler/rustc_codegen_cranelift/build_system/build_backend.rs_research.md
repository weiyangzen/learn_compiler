# Research: sources/rust/compiler/rustc_codegen_cranelift/build_system/build_backend.rs

## Purpose

`build_backend.rs` builds the local cg_clif dylib that wrapper compilers later load as a `-Zcodegen-backend`.

## Important APIs/Data Structures

The central API is `build_backend(dirs, bootstrap_host_compiler, use_unstable_features, panic_unwind_support) -> PathBuf`. The `CG_CLIF` `CargoProject` points at the source root and target directory `cg_clif`.

## Control Flow

The function opens a log group, creates a cargo build command with the bootstrap compiler, merges existing `RUSTFLAGS`, adds `-Zallow-features=rustc_private,f16,f128`, enables incremental release builds unless disabled, optionally enables expensive checks, unstable features, or unwinding, builds in release mode without embedded metadata, and returns the expected dylib path using `rustc --print file-names`.

## Dependencies

Dependencies include `CargoProject`, `Compiler`, `Dirs`, shared rustflag encoding helpers, `get_file_name`, environment variables such as `CARGO_BUILD_INCREMENTAL` and `CG_CLIF_EXPENSIVE_CHECKS`, and Cargo/rustc.

## Integration Points

It integrates with `main.rs` when no `--use-backend` is provided, and its returned dylib is copied into `dist/lib` by `build_sysroot.rs` and passed to ABI Cafe/tests.

## Risks

Risks include rustc-private API breakage, mismatched feature flags, stale incremental artifacts, and incorrect dylib filename derivation on unusual targets. Expensive checks alter compiler behavior and performance.

## Test/Build Signals

Build signals are the `[BUILD] rustc_codegen_cranelift` step completing and the returned dylib existing under `build/cg_clif/<triple>/release/`. Downstream test signals are successful sysroot and example compilation with that dylib.
