# Research: sources/rust/src/tools/miri/src/shims/x86/mod.rs

## Purpose

This file is the central x86 intrinsic shim module for Miri. It routes `llvm.x86.*` intrinsic names to specialized submodules and provides shared SIMD helper implementations for floating-point comparisons/min/max, approximate unary operations, rounding, shifts, dot products, bit tests, packing, byte shuffles, carry-less multiplication, multiply-add operations, and carry/borrow arithmetic.

## Important APIs/data structures

- `EvalContextExt::emulate_x86_intrinsic` is the top-level dispatcher for x86 LLVM intrinsics after the `llvm.x86.` prefix has been recognized.
- Submodules include `aesni`, `avx`, `avx2`, `avx512`, `bmi`, `gfni`, `sha`, `sse`, `sse2`, `sse3`, `sse41`, `sse42`, and `ssse3`.
- `FloatBinOp` models comparison truth tables plus SSE-style min/max semantics.
- `FloatUnaryOp` models approximate reciprocal and reciprocal-square-root.
- `ShiftOp` models packed scalar-count shifts.
- Shared helpers include `bin_op_simd_float_first`, `bin_op_simd_float_all`, `unary_op_ss`, `unary_op_ps`, `round_first`, `round_all`, `convert_float_to_int`, `split_simd_to_128bit_chunks`, `horizontal_bin_op`, `conditional_dot_product`, `test_bits_masked`, `test_high_bits_masked`, `mpsadbw`, `psadbw`, `pmaddwd`, `pmaddbw`, `permute`, `permute2`, `pmulhrsw`, `pclmulqdq`, `pshufb`, packing helpers, `psign`, and `carrying_add`.

## Control flow

The top-level dispatcher strips `llvm.x86.`, then handles a small number of common intrinsics directly: addcarry/subborrow, `sse2.pause`, and `pclmulqdq` width variants. It delegates by name prefix to specific submodules for BMI, GFNI, SHA, SSE-family, AES-NI, AVX, AVX2, and AVX512. Handled cases write `dest` and return `NeedsReturn`; otherwise the dispatcher returns `NotSupported`.

Shared helpers generally project vector operands with `project_to_simd` or transmute them into array/chunk layouts, assert lane relationships, iterate lanes or 128-bit chunks, read scalar/immediate values, compute the operation, and write results to projected destination lanes.

Floating helpers reproduce x86-specific behavior for NaN and signed zero in min/max and comparison masks. Rounding helpers map immediate bits to `rustc_apfloat::Round`, assuming default round-to-nearest when hardware status-register state would be required. Integer helpers implement x86 semantics for saturation, wrapping, high-bit tests, byte shuffles, SAD, and packing.

## Dependencies

The file depends on Rust compiler internals for layouts, MIR binary operations, ABI classification, symbols, and target architecture/feature checks. It uses `rustc_apfloat` for IEEE float semantics and Miri core APIs for memory, scalar conversion, SIMD projection, operand copying, arithmetic, and scheduling.

It also depends on all sibling x86 submodules for delegated intrinsic groups.

## Integration points

This is the module-level integration point between Miri's generic intrinsic emulation and x86-specific behavior. Specialized files call back into helpers defined here to avoid duplicating semantics across SSE, AVX, AVX2, and AVX512 widths.

The dispatcher enforces target features via `expect_target_feature_for_intrinsic` at the point where a feature is semantically required. Some operations additionally check target architecture, such as 64-bit addcarry/subborrow on `x86_64`.

## Risks

The file encodes many hardware-specific semantics manually. Risk areas include floating-point corner cases, SIMD lane/chunk layout assumptions, immediate-bit interpretation, rounding mode approximations, and operations where Miri intentionally does not model hardware status registers.

Many helpers assert structural invariants. These are suitable for compiler-generated intrinsic calls but can panic if the intrinsic signature or layout contract changes. Approximate reciprocal operations inject random float error and therefore intentionally do not match exact hardware bit patterns.

## Test/build signals

There are no local tests in this file. Runtime safety relies on target-feature checks, lenient signature validation, projection/layout assertions, and conversion checks. Build success also validates that all submodule delegation traits and shared helpers remain in sync.
