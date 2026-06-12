# Research: sources/rust/compiler/rustc_codegen_gcc/src/gcc_util.rs

## Purpose

`gcc_util.rs` translates rustc target CPU and target feature settings into GCC-compatible feature and architecture names. It computes global GCC feature strings from target specs and command-line flags.

## Important APIs/Data Structures

- `global_gcc_features(sess) -> Vec<String>` builds the ordered feature list.
- `to_gcc_features(sess, s) -> SmallVec<[&str; 2]>` maps Rust/LLVM feature names to GCC feature names, sometimes expanding one Rust feature into multiple GCC features.
- `target_cpu(sess) -> &str` returns the requested or default CPU after native/architecture mapping.
- Internal helpers: `gcc_features_by_flags`, `arch_to_gcc`, and `handle_native`.

## Control Flow

`global_gcc_features` builds a vector of backend features in precedence order. It defines a closure that maps Rust feature names through `to_gcc_features`, recursively maps resulting feature names again, prefixes disabled features with `-`, and appends them. Target-spec-implied features are added first, explicit `-C target-feature` features follow, then flag-derived retpoline features are appended.

`to_gcc_features` matches on target architecture and feature string. x86/x86-64 mappings rename features such as `pclmulqdq` to `pclmul`, `rdrand` to `rdrnd`, and `cmpxchg16b` to `cx16`, and add dependencies for some AVX-512 features. AArch64 mappings translate Rust feature names such as `fp16`, `sve`, and `pmuv3` to GCC names and add `neon` when Rust couples FP and Neon expectations.

`target_cpu` uses `-C target-cpu` if present, otherwise `sess.target.cpu`, and `handle_native` resolves `"native"` through GCC target info under `feature = "master"`.

## Dependencies

- `rustc_codegen_ssa::target_features` supplies target-spec and flag feature extraction plus retpoline helpers.
- `rustc_session::Session` supplies target architecture, CPU, and codegen flags.
- `rustc_target::spec::Arch` drives architecture-specific mappings.
- `gccjit::Context` is used in master builds to resolve native architecture.

## Integration Points

- `base.rs` uses `target_cpu` to add `-march=<cpu>` when the CPU is not generic.
- Other backend code can use `global_gcc_features` for function-level or module-level feature attributes.
- Feature naming must align with GCC's accepted target attributes/options and rustc's target-feature frontend.

## Risks

- `handle_native("native")` is `unimplemented!()` in non-master builds.
- Feature precedence has an explicit FIXME about ambiguous ordering between `-C target-cpu` and `--target`.
- Recursive `to_gcc_features` application can duplicate feature names.
- The mapping table is partial and architecture-specific; unsupported or renamed GCC features may pass through unchanged and fail later.
- Some comments note suspected missing features, such as x87 and reserve-x18 handling.

## Test/Build Signals

- Target-feature tests should cover x86/x86-64 renamed features, AVX-512 dependency expansions, and AArch64 FP/Neon coupling.
- `-C target-cpu=native` tests require master libgccjit support.
- Cross-target builds should verify `arch_to_gcc` mappings for m68k-style CPU names.
- Retpoline flag tests should verify features from rustc_codegen_ssa are preserved.
