# Research: sources/llvm-project/mlir/lib/Dialect/AMDGPU/Transforms/EmulateAtomics.cpp

## Purpose
Implements the AMDGPU pass and pattern population that emulate unsupported raw-buffer atomic operations using compare-and-swap loops.

## Important APIs/data structures
Entry points are `populateAmdgpuEmulateAtomicsPatterns` and `AmdgpuEmulateAtomicsPass::runOnOperation`. `RawBufferAtomicByCasPattern<AtomicOp, ArithOp>` rewrites atomics to load/operate/cmpswap loops. Helpers include `patchOperandSegmentSizes`, `flattenVecToBits`, and `Chipset::parse`.

## Control Flow
The pass parses the target chipset, marks unknown ops legal, then marks specific raw-buffer atomics illegal or dynamically legal based on chipset and element type. The rewrite pattern creates an initial `RawBufferLoadOp`, splits the block, creates a loop block, applies the arithmetic operation, emits `RawBufferAtomicCmpswapOp`, compares the observed value bitwise, and branches until the CAS succeeds.

## Dependencies
Depends on AMDGPU dialect and chipset utilities, Arith, ControlFlow, Vector, builtin attributes, type utilities, and dialect conversion.

## Integration Points
Used by AMDGPU lowering pipelines before lowering to hardware targets that lack specific atomic instructions. The pattern preserves unknown attributes by patching `operandSegmentSizes` instead of rebuilding attributes from scratch.

## Risks
Chipset legality must match hardware support. CAS-loop expansion changes control flow and can affect convergence/performance. Bitwise compare handling for vectors and floats is delicate because CAS is integer-oriented downstream.

## Test/build signals
Tests should cover gfx9/gfx10/gfx11/gfx950 legality choices, fp16/bf16/f64 cases, generated CFG shape, preserved attributes, operand segment sizes, and vector/float bitcast comparison paths.
