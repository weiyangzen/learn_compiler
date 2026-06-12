# Research: sources/rust/compiler/rustc_target/src/target_features.rs

## Purpose
Defines Rust-recognized target features, their stability, implied-feature relationships, ABI restrictions, tied features, and vector ABI feature requirements. This is the central rustc target-feature registry used for `#[target_feature]`, `#[cfg(target_feature)]`, `-Ctarget-feature` diagnostics, and ABI soundness checks.

## Important APIs/Data Structures
`RUSTC_SPECIFIC_FEATURES` currently contains `crt-static`. `Stability` encodes whether a feature is stable, cfg-stable but toggle-unstable, unstable, or forbidden. `ImpliedFeatures` maps a feature to additive dependencies. Large per-architecture tables cover ARM, AArch64, x86, Hexagon, PowerPC, MIPS, NVPTX, RISC-V, Wasm, BPF, CSKY, LoongArch, s390x, SPARC, M68K, and AVR. `FeatureConstraints` returns ABI-required and ABI-incompatible feature slices.

## Control Flow
`Stability` methods answer whether features may appear in cfgs, require nightly, or may be toggled. `all_rust_features()` chains all architecture tables for rustdoc/global discovery. `Target::rust_target_features()` selects the per-arch feature table. `Target::implied_target_features()` builds a map and traverses transitive implications. `Target::abi_required_features()` matches on architecture and ABI selectors to return required/incompatible features for x86, x86_64, ARM, AArch64, RISC-V, LoongArch, s390x, AVR, or no constraints.

## Dependencies
Uses `FxHashMap`/`FxHashSet`, `StableHash`, `Symbol`, `sym`, and target spec types including `Arch`, `FloatAbi`, `LlvmAbi`, `RustcAbi`, and `Target`. Many entries depend on lang feature symbols for nightly gates.

## Integration Points
The compiler uses these tables for target-feature validation, cfg availability, feature-gate diagnostics, rustdoc primitive documentation, LLVM feature mapping, and ABI checks. Vector ABI arrays integrate with extern ABI validation for fixed and scalable vector types.

## Risks
Feature implications must remain additive and transitive; missing implications can bypass ABI or stability checks. Forbidden ABI features are soundness-critical. Adding a new architecture table requires updating `all_rust_features()` and target match arms. LLVM feature naming mismatches require codegen translation updates outside this file.

## Test/Build Signals
Compiler test signals include target-feature gate UI tests, cfg tests, ABI/vector ABI diagnostics, rustdoc target-feature listings, and full rustc builds. The comments require checking stdarch names and LLVM support when adding features.
