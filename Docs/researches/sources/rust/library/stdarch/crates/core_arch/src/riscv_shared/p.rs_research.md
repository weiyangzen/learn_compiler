# Research: sources/rust/library/stdarch/crates/core_arch/src/riscv_shared/p.rs

## Purpose
This file implements shared RISC-V Packed SIMD (`P`) extension intrinsics. Because the extension is noted as unratified and not fully supported by upstream LLVM, it encodes instructions manually with inline `.insn` assembly.

## Important APIs/Data Structures
- All public APIs operate on `usize` packed register values, with shift amounts passed as `u32` or `i32` where required.
- Arithmetic families include packed 16-bit and 8-bit add/subtract, halving, unsigned halving, and saturating variants.
- Cross and straight add/subtract families include `cras16`, `crsa16`, `stas16`, `stsa16` and their rounded/saturating/unsigned variants.
- Shift families include `sra*`, `sra*u`, `srl*`, `srl*u`, `sll*`, `ksll*`, `kslra*`, and `kslra*u`.
- Comparison, min/max, absolute, count-leading, swap, unpack, pack, sum-of-absolute-differences, multiply-accumulate, and halfword saturating operations are exposed as individual functions.

## Control Flow
- Each wrapper declares a local `value: usize`, executes a single inline assembly `.insn` with opcode/funct fields for the target P instruction, and returns the output register.
- Three-operand accumulation functions such as `pbsada`, `smaqa`, `umaqa`, and `smaqasu` take an accumulator plus two packed operands and emit a corresponding register instruction.
- There are no runtime branches or fallback paths.

## Dependencies
- Depends on `crate::arch::asm`.
- Test builds import `stdarch_test::assert_instr`.
- Every public item is unstable under `#[unstable(feature = "riscv_ext_intrinsics", issue = "114544")]`.

## Integration Points
- Re-exported by `riscv_shared/mod.rs` and thereby made available to both RV32 and RV64 architecture modules.
- The API is intentionally close to instruction names, making it a low-level building block for DSP-style packed integer code.
- Since the P extension lacks upstream LLVM serialization support in this source, instruction encoding is owned locally by this file.

## Risks
- The file comments explicitly state the P extension is unratified; instruction encodings or names may change.
- The `assert_instr(unknown)` markers only verify compilation, not final mnemonic selection.
- Manual `.insn` encodings are easy to mistype and hard to validate without architecture-specific execution tests.
- Using `usize` means lane packing width changes with XLEN, so callers must account for RV32 versus RV64 register width.

## Test/Build Signals
- Each function carries `#[cfg_attr(test, assert_instr(unknown))]`, a compile-oriented placeholder until LLVM can serialize the P extension instructions.
- There are no local value tests.
- Cross-target build coverage is essential because all wrappers rely on inline assembly acceptance.
