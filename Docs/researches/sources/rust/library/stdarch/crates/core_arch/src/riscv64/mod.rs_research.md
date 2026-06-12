# Research: sources/rust/library/stdarch/crates/core_arch/src/riscv64/mod.rs

## Purpose
This file is the RV64-specific RISC-V architecture module. It exports RV64 cryptography intrinsics and implements RV64-only hypervisor load/store helpers using inline assembly.

## Important APIs/Data Structures
- Private submodule:
  - `zk`
- Public re-export:
  - `pub use zk::*`
- RV64-only hypervisor memory helpers:
  - `hlv_wu`
  - `hlv_d`
  - `hsv_d`
- Uses raw pointer parameters and integer return values for virtual-machine memory access instructions.

## Control Flow
- Module-level control flow consists of re-exporting `zk`.
- Each hypervisor helper emits one inline assembly instruction using `.insn` encoding:
  - `hlv_wu` and `hlv_d` use `lateout(reg)` for loaded values.
  - `hsv_d` writes a source register to the destination pointer.
- All three helpers are unsafe because they perform explicit virtual supervisor/user memory accesses.

## Dependencies
- Depends on `crate::arch::asm`.
- Depends on sibling `riscv64/zk.rs` for RV64 scalar cryptography APIs.
- Stability is under `#[unstable(feature = "riscv_ext_intrinsics", issue = "114544")]`.

## Integration Points
- This is the `core::arch::riscv64` entry point for RV64-only APIs.
- Complements `riscv_shared/mod.rs`, which provides shared fences, hints, and smaller hypervisor memory operations.
- The hypervisor helpers map directly to RISC-V H-extension style instructions for low-level kernels or runtimes.

## Risks
- Inline `.insn` encodings must stay correct until assembler mnemonic support is universally available.
- Pointer validity, privilege mode, and address translation state are caller responsibilities.
- The helpers do not perform target-feature checks in the function attributes, so availability is governed by the target environment and caller usage.

## Test/Build Signals
- This file has no local tests or `assert_instr` markers for the hypervisor helpers.
- Build success validates inline assembly syntax for RV64.
- Cryptography instruction checks live in `riscv64/zk.rs`.
