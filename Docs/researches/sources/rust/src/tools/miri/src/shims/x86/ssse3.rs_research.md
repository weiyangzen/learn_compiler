# Research: sources/rust/src/tools/miri/src/shims/x86/ssse3.rs

## Purpose
Emulates selected SSSE3 LLVM intrinsics for byte shuffle, horizontal saturating arithmetic, multiply-add, rounded high multiply, and sign application on packed integers.

## Important APIs/Data Structures
`EvalContextExt::emulate_x86_ssse3_intrinsic`, `pshufb`, `horizontal_bin_op`, `pmaddbw`, `pmulhrsw`, and `psign`, with `mir::BinOp` used to choose add versus subtract.

## Control Flow
The dispatcher checks the `ssse3` target feature, strips `llvm.x86.ssse3.`, validates arguments for the matched intrinsic, then delegates to shared packed-integer helpers. The horizontal add/sub arm selects `mir::BinOp::Add` or `Sub` and requests saturating behavior.

## Dependencies
Depends on compiler ABI/type metadata, Miri operand handling, and shared x86 SIMD helper implementations in the parent module.

## Integration Points
Receives LLVM intrinsic calls produced by Rust SSSE3 `core::arch` functions such as `_mm_shuffle_epi8`, `_mm_hadds_epi16`, `_mm_hsubs_epi16`, `_mm_maddubs_epi16`, `_mm_mulhrs_epi16`, and `_mm_sign_epi*`.

## Risks
Packed signedness and saturation behavior are easy to regress. `pshufb` mask interpretation and `pmulhrsw` rounding/truncation semantics need exact lane-level tests because small bit mistakes produce plausible but wrong values.

## Test/Build Signals
Build signals are normal Miri compilation. Runtime signals should include SSSE3 target-feature tests for lane shuffles, negative/zero sign operands, saturation boundaries, and rounded multiply cases.
