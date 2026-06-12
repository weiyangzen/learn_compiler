# Research: sources/rust/compiler/rustc_codegen_cranelift/src/intrinsics/llvm_aarch64.rs

## Purpose

This file emulates selected AArch64 LLVM intrinsics, mostly NEON operations, for the Cranelift backend. It lowers many intrinsics to lane-wise Cranelift SIMD scalar operations and uses generated inline assembly when Cranelift lacks an exact instruction.

## Important APIs/Data Structures

- `codegen_aarch64_llvm_intrinsic_call(fx, intrinsic, args, ret, target)`: AArch64 intrinsic dispatcher.
- Inline assembly integration through `CInlineAsmOperand` and `codegen_inline_asm_inner`.
- Handled operations include barriers, vector loads, abs/cls/rbit, floating conversions and reciprocal estimate/step, saturating add/sub, min/max, pairwise operations, reductions, table lookup, and selected horizontal reductions.
- Shared helpers include `simd_for_each_lane`, `simd_pair_for_each_lane`, `simd_pair_for_each_lane_typed`, `simd_horizontal_pair_for_each_lane`, and `simd_reduce`.

## Control Flow

The dispatcher matches exact names and prefixes. Simple operations lower to Cranelift instructions such as `fence`, `iabs`, `cls`, `bitrev`, `fmin`, `fmax`, `iadd`, `smin`, `umin`, `smax`, and `umax`. Some NEON instructions create stack slots for inputs and outputs, then call `codegen_inline_asm_inner` with fixed AArch64 registers and `NOSTACK` options. Reduction operations iterate lanes with helper functions. Table lookup intrinsics manually read indexed lanes and select zero when indices are out of range. Unsupported names warn and emit a nounwind panic path.

## Dependencies

The file depends on rustc inline assembly template and register metadata, local inline assembly lowering, common intrinsic SIMD helpers, the prelude, and numeric helpers such as `crate::num::codegen_saturating_int_binop`.

## Integration Points

`intrinsics/llvm.rs` delegates all `llvm.aarch64*` names here. The module integrates with inline assembly wrapper generation for exact NEON instructions and writes results through ordinary `CPlace` operations so callers use the same return-block protocol as generic intrinsics.

## Risks

- Several exact hardware operations are approximated with scalar lane loops; semantics must match NEON behavior for signedness, saturation, and NaN handling.
- Inline asm snippets assume fixed AArch64 registers and stack materialization with `force_stack`.
- Unsupported shift/narrow cases are present only in commented code, so matching names currently fall into the warning/panic fallback.
- Table lookup code has fixed vector lengths and comments note missing generalization.

## Test/Build Signals

Signals include AArch64 stdarch tests for NEON abs, cls, rbit, saturating arithmetic, min/max reductions, pairwise operations, reciprocal estimates, table lookup, and fcvtns. Unsupported intrinsic tests should observe a warning and panic codegen path rather than silent miscompilation.
