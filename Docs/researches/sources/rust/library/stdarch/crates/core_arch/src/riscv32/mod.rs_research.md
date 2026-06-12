# Research: sources/rust/library/stdarch/crates/core_arch/src/riscv32/mod.rs

## Purpose
This file is the RV32-specific RISC-V architecture module. It exposes 32-bit RISC-V cryptography intrinsics from the local `zk` submodule.

## Important APIs/Data Structures
- Private submodule:
  - `zk`
- Public re-export:
  - `pub use zk::*`
- The exported APIs include RV32 AES, bit shuffle, and SHA-512 helper intrinsics implemented in `riscv32/zk.rs`.

## Control Flow
- There is no runtime control flow. The module only includes `zk.rs` and re-exports its public items.

## Dependencies
- Depends on sibling `riscv32/zk.rs`.
- Public API exposure is gated by `#[unstable(feature = "riscv_ext_intrinsics", issue = "114544")]`.

## Integration Points
- This is the `core::arch::riscv32` entry point for RV32-only intrinsics.
- It complements `riscv_shared/mod.rs`, which carries intrinsics common to both RV32 and RV64.
- The module boundary keeps RV32-only operations such as `zip`, `unzip`, and split SHA-512 transforms out of the RV64 namespace.

## Risks
- Re-export-only modules can accidentally broaden or shrink public API surface when submodule contents change.
- RV32-specific APIs must not be moved into shared or RV64 modules without checking ISA availability.
- The unstable feature gate must remain aligned with other RISC-V architecture modules.

## Test/Build Signals
- The file has no local tests.
- Build success validates module wiring; instruction-level checks live in `riscv32/zk.rs`.
