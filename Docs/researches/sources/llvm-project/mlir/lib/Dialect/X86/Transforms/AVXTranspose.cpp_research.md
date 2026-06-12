# Research: sources/llvm-project/mlir/lib/Dialect/X86/Transforms/AVXTranspose.cpp

## Purpose
This file implements specialized AVX2 lowering patterns for selected `vector.transpose` shapes, currently f32 4x8 and 8x8 transposition slices. It models AVX intrinsics as vector shuffles plus limited inline assembly for blend instructions.

## Important APIs/data structures
- Inline/intrinsic helpers include `mm256BlendPsAsm`, `mm256UnpackLoPs`, `mm256UnpackHiPs`, `mm256ShufflePs`, `mm256Permute2f128Ps`, and `mm256BlendPs`.
- Higher-level transpose routines are `transpose4x8xf32` and `transpose8x8xf32`.
- `TransposeOpLowering` rewrites eligible `vector::TransposeOp` instances based on `LoweringOptions` transpose flags.
- `populateSpecializedTransposeLoweringPatterns` registers the lowering pattern.

## Control Flow
The rewrite checks for f32 vectors and uses `vector::isTranspose2DSlice` to identify an n-D vector with exactly two non-unit transposed dimensions. It shape-casts the input to a 2-D vector, extracts rows as 1-D vectors, applies the selected AVX2 transpose sequence, inserts rows back into a 2-D result, shape-casts to the original result type, and replaces the transpose. The 8x8 path uses inline Intel-syntax `vblendps` for selected blend steps.

## Dependencies
The file depends on Arith, LLVM dialect inline assembly, Vector IR, VectorUtils, X86 transform headers, pattern matching, and LLVM formatting helpers. It uses AVX2 `MaskHelper` utilities declared in X86 headers.

## Integration Points
X86 lowering pipelines call `populateSpecializedTransposeLoweringPatterns` when `LoweringOptions` request AVX2 specialized transpose lowering. The generated IR remains mostly Vector dialect shuffles plus LLVM inline asm, feeding later vector/LLVM lowering.

## Risks
The rewrite is intentionally narrow: only f32 and 4x8/8x8 slices are supported. The inline assembly constraint string is noted as brittle and must match LLVM's parser. Shape casts assume the n-D slice can be flattened/re-expanded without semantic changes. Mask constants and shuffle masks are hand-encoded, so lane-order tests are critical.

## Test/build signals
Tests should check 4x8 and 8x8 f32 transpose lowering, n-D unit-dim slice cases, option gating, and rejection of unsupported element types/shapes. Build signals include successful linking against LLVM dialect inline asm and VectorUtils.
