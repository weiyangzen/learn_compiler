# Research: sources/rust/compiler/rustc_codegen_llvm/src/llvm_util.rs

## Purpose

`llvm_util.rs` initializes LLVM for rustc, configures LLVM command-line options, maps Rust target features to LLVM feature names, computes target configuration for `cfg(target_feature)`, prints LLVM target CPUs/features, and exposes target CPU/tuning helpers.

## Important APIs and Data Structures

- `init`, `configure_llvm`, and `require_inited` manage one-time LLVM setup through a global `Once`.
- `TargetFeatureFoldStrength` and `LLVMFeature` model Rust-to-LLVM feature mappings plus dependent feature expansion.
- `to_llvm_features` handles architecture-specific feature renames, filtering, and dependency insertion.
- `target_config` computes `TargetConfig` and reliability flags for `f16`/`f128`.
- `print_version`, `get_version`, `print_passes`, and `print` expose LLVM version/pass/target information.
- `global_llvm_features`, `target_cpu`, `tune_cpu`, and `target_has_mnemonic` build backend feature/CPU inputs from session and target options.

## Control Flow

`init` verifies LLVM is multithreaded, then `configure_llvm` installs error handlers, disables crash dialogs on CI, constructs LLVM option strings from target and user arguments, avoids overriding user-specified options unless forced, initializes time tracing when requested, initializes available targets, and passes options to LLVM.

Feature conversion first checks the LLVM major version and target architecture, then returns the LLVM feature name plus any dependencies. `target_config` creates an informational target machine, asks `cfg_target_feature` to compare rustc-supported features with LLVM's reported feature state, then adjusts experimental float reliability based on known target/version issues. Printing functions create an informational target machine and format CPU/feature lists, including a `native` pseudo-CPU when host and target architectures match.

## Dependencies

The file depends on `Session`, target specification enums (`Arch`, `Os`, `Env`, ABI and relocation data), `rustc_codegen_ssa::target_features`, `wants_wasm_eh`, `TargetConfig`, LLVM FFI, `SmallCStr`, `FxHashSet`, `SmallVec`, and backend target-machine creation.

## Integration Points

This module feeds early backend initialization, `rustc --print target-cpus`, `rustc --print target-features`, `cfg(target_feature)` computation, `-Ctarget-cpu`, `-Ctarget-feature`, wasm EH, sanitizer feature flags, retpoline flags, fixed register flags, and backend codegen target-machine setup.

## Risks

Incorrect feature mapping can crash LLVM, silently miscompile target-feature-gated code, or expose unsupported features in `cfg`. Option ordering matters because LLVM's parser is last-wins. Float reliability gating must track LLVM and platform bugs. `native` host queries are only valid for same-architecture host/target combinations. Initialization must happen once and before APIs that require configured LLVM.

## Test and Build Signals

Signals include bootstrap builds across multiple LLVM versions, `--print target-cpus/features` output tests, target-feature cfg tests, wasm EH tests, sanitizer and retpoline flag tests, cross-target codegen, and successful use of `-Cllvm-args`, `-Ctarget-cpu=native`, and `-Ztune-cpu`.
