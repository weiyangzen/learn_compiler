# Research: sources/rust/library/stdarch/crates/core_arch/src/mod.rs

## Purpose

`mod.rs` is the root module for Rust's `core_arch` crate. It wires target-specific intrinsic modules into the public `core::arch` namespace, attaches the shared architecture documentation, and controls which implementation modules are compiled for each target architecture or for documentation builds.

## Important APIs and Data Structures

- `pub mod arch` is the primary public API surface. It contains per-architecture submodules such as `x86`, `x86_64`, `arm`, `aarch64`, `riscv32`, `riscv64`, `wasm32`, `wasm64`, `wasm`, `mips`, `mips64`, `powerpc`, `powerpc64`, `nvptx`, `amdgpu`, `loongarch32`, `loongarch64`, `s390x`, and `hexagon`.
- Each `arch::<target>` submodule re-exports items from private implementation modules under `crate::core_arch::<target>` or shared modules such as `riscv_shared`, `loongarch_shared`, and `wasm32`.
- `#[doc = include_str!("core_arch_docs.md")]` attaches the crate-level architecture-intrinsics documentation to `arch`.
- Feature stability attributes describe the public contract: stable x86, x86_64, aarch64 NEON, and wasm32 APIs coexist with many unstable architecture families such as PowerPC, NVPTX, AMDGPU, LoongArch, s390x, Hexagon, and RISC-V extension intrinsics.
- The private module list at the bottom declares implementation modules behind `#[cfg]` and `#[doc(cfg(...))]` gates.

## Control Flow

This file has no runtime control flow. Its behavior is compile-time module selection. The compiler evaluates `target_arch`, `target_family`, and `doc` configuration predicates to decide which private implementation modules exist and which public re-export modules appear under `arch`.

The `arch` module acts as a re-export dispatcher. For example, `arch::powerpc` is available on `target_arch = "powerpc"` or documentation builds and re-exports `crate::core_arch::powerpc::*`; `arch::powerpc64` re-exports `crate::core_arch::powerpc64::*`; `arch::nvptx` re-exports `crate::core_arch::nvptx::*`; and `arch::riscv64` combines RV64-specific intrinsics with `riscv_shared` because RV64 includes the RV32 instruction subset.

## Dependencies

- Internal macros come from `mod macros` with `#[macro_use]`.
- Test-only helpers come from `mod test` and `use test::assert_eq_const`.
- Shared implementation modules include `riscv_shared`, `arm_shared`, `loongarch_shared`, and `simd`.
- Target modules are local siblings such as `x86`, `aarch64`, `powerpc`, `nvptx`, `amdgpu`, and `hexagon`.
- Documentation generation depends on `doc(cfg(...))`, the `doc` cfg path, and `core_arch_docs.md`.

## Integration Points

`mod.rs` is the integration point between internal stdarch implementations and the stable or unstable `core::arch`/`std::arch` user-facing namespaces. Any architecture module added under `src/` must be declared here and re-exported through `arch` to become reachable through the public intrinsic API.

It also coordinates cross-target sharing. `x86_64` re-exports both x86 and x86_64 items, `wasm64` and `wasm` re-export wasm32 intrinsics, `mips64` reuses the `mips` module, and LoongArch/RISC-V public modules combine target-specific and shared implementation modules.

## Risks

- Incorrect `#[cfg]` gates can hide intrinsics on a supported target or expose them on an unsupported target.
- Re-export mistakes can create public API regressions even when the implementation module still compiles.
- Stability attributes must stay aligned with Rust's feature gates; accidentally stabilizing or de-stabilizing a module changes the language/library surface.
- Shared re-export patterns are architecture-sensitive. For example, changing the RV64/RV32 or wasm64/wasm32 relationship can break code that relies on currently shared instruction sets.
- Documentation builds rely on `doc` cfg paths, so missing `doc` branches can make APIs disappear from generated docs even when target builds work.

## Test and Build Signals

- A successful `core_arch` build for each target family is the main signal that the module graph and cfg gates are valid.
- Documentation builds should show every intended target namespace under `core::arch` with correct `doc(cfg)` annotations.
- Architecture-specific stdarch tests exercise the modules re-exported here; failures can indicate a missing module declaration or wrong public re-export.
- I did not run tests for this research pass. A targeted validation would include `cargo check` or Rust library build checks for representative targets such as x86_64, aarch64, powerpc, nvptx64, and a docs build.
