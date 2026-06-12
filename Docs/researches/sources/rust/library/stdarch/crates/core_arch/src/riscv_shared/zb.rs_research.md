# Research: sources/rust/library/stdarch/crates/core_arch/src/riscv_shared/zb.rs

## Purpose
This file implements shared RISC-V bit-manipulation intrinsics used by both RV32 and RV64. It wraps LLVM builtins for byte OR-combine and carry-less multiply operations.

## Important APIs/Data Structures
- Architecture-specific LLVM bindings:
  - RV32: `llvm.riscv.orc.b.i32`, `clmul.i32`, `clmulh.i32`, `clmulr.i32`
  - RV64: `llvm.riscv.orc.b.i64`, `clmul.i64`, `clmulh.i64`, `clmulr.i64`
- Public APIs:
  - `orc_b`
  - `clmul`
  - `clmulh`
  - `clmulr`
- All public functions use `usize` to represent one XLEN-wide register.

## Control Flow
- Each public wrapper uses `#[cfg(target_arch = ...)]` blocks to select the RV32 or RV64 LLVM intrinsic.
- Inputs are cast from `usize` to `i32` or `i64`; results are cast back to `usize`.
- There are no algorithmic loops or fallback implementations.

## Dependencies
- Depends on LLVM RISC-V bit-manipulation intrinsics via `unsafe extern "unadjusted"` blocks.
- Test instrumentation depends on `stdarch_test::assert_instr`.
- Target features:
  - `orc_b` requires `zbb`.
  - `clmul` and `clmulh` require `zbkc`.
  - `clmulr` requires `zbc`.

## Integration Points
- Re-exported by `riscv_shared/mod.rs`.
- Used as architecture-neutral RISC-V bitmanip public surface for both `core::arch::riscv32` and `core::arch::riscv64`.
- Carry-less multiply operations are relevant to cryptographic polynomial arithmetic and pair with crypto extension wrappers in `zk.rs`.

## Risks
- Correctness depends on LLVM lowering the selected intrinsic to the expected instruction for each XLEN.
- `usize` hides the signed casts used for extern calls; bit preservation depends on two's-complement reinterpretation.
- Target-feature attributes must match the ISA extension that actually provides each instruction.

## Test/Build Signals
- All four public wrappers carry active `assert_instr` markers: `orc.b`, `clmul`, `clmulh`, and `clmulr`.
- There are no local value tests.
- Both RV32 and RV64 builds are needed to cover both extern binding sets.
