# Research: sources/rust/library/stdarch/crates/core_arch/src/riscv_shared/mod.rs

## Purpose
This file defines RISC-V intrinsics shared by RV32 and RV64. It aggregates shared packed-SIMD, bit-manipulation, and cryptography submodules, and provides inline-assembly wrappers for hints, fences, supervisor/hypervisor translation maintenance, virtual-machine memory access, and floating-point rounding-mode reads.

## Important APIs/Data Structures
- Submodules and re-exports:
  - `p`
  - `zb`
  - `zk`
- Hint and synchronization APIs:
  - `pause`, `nop`, `wfi`, `fence_i`
- Supervisor translation APIs:
  - `sfence_vma*`
  - `sinval_vma*`
  - `sfence_w_inval`, `sfence_inval_ir`
- Hypervisor memory APIs:
  - `hlv_b`, `hlv_bu`, `hlv_h`, `hlv_hu`, `hlv_w`
  - `hlvx_hu`, `hlvx_wu`
  - `hsv_b`, `hsv_h`, `hsv_w`
- Hypervisor fence and invalidation APIs:
  - `hfence_vvma*`, `hfence_gvma*`
  - `hinval_vvma*`, `hinval_gvma*`
- Floating-point control read:
  - `frrm`

## Control Flow
- Most functions are one inline assembly block with fixed operands and options.
- Families with address-space, virtual-address, VMID, or guest-address variants encode all, address-only, id-only, and address-plus-id forms by substituting `x0` for omitted operands.
- Some instructions use textual mnemonics (`nop`, `wfi`, `fence.i`, `sfence.vma`, `frrm`), while newer or less-supported instructions use `.insn` numeric encodings.
- `pause` temporarily enables `+zihintpause` around the instruction without requiring a function-level `target_feature`.

## Dependencies
- Depends on `crate::arch::asm`.
- Depends on sibling files `p.rs`, `zb.rs`, and `zk.rs` for shared extension APIs.
- All public items are unstable under `riscv_ext_intrinsics`.

## Integration Points
- Re-exported into the architecture-specific RISC-V public surfaces by the broader `core_arch` module tree.
- Provides common low-level OS, hypervisor, and runtime primitives used independently of RV32/RV64 word-size-specific crypto wrappers.
- The initial module documentation documents why floating-point CSR setters and exception-flag accessors are intentionally omitted from Rust intrinsics.

## Risks
- Many wrappers are unsafe because they affect privilege state, translation caches, instruction fetch coherence, or virtual-machine memory.
- Numeric `.insn` encodings are fragile if specification encodings change or assembler support diverges.
- `frrm` reads rounding mode despite the file explicitly avoiding rounding-mode mutation; callers must not infer Rust floating-point exception or rounding semantics from it.

## Test/Build Signals
- This file contains no local test module and no active `assert_instr` attributes.
- Build success validates inline assembly syntax for the target architecture.
- The submodules it re-exports provide their own instruction assertions where available.
