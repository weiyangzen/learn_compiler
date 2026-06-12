# Research: sources/llvm-project/mlir/lib/Dialect/XeGPU/Transforms/XeGPUArrayLengthOptimization.cpp

## Purpose

`XeGPUArrayLengthOptimization.cpp` defines rewrite patterns that convert wide 2D XeGPU tensor descriptors into descriptors with `array_length`, adjust `xegpu.load_nd` result shapes to the stacked register layout, and remap `vector.extract_strided_slice` offsets accordingly.

## Important APIs/data structures

- `getSubgroupSize()` reads the target chip string through XeGPU utilities and uArch lookup, falling back to subgroup size 16.
- `computeArrayLength()` derives array length from FCD size and subgroup size.
- `needsOptimization()` recognizes 2D tensor descriptors whose FCD is a larger multiple of subgroup size and whose array length is still 1.
- `hasNonIdentityTranspose()` and `hasTransposeLaneLayout()` reject cases reserved for transpose handling.
- Rewrite patterns are `OptimizeCreateNdDescOp`, `OptimizeLoadNdOp`, and `UpdateExtractStridedSliceOp`.
- The public entry point is `xegpu::populateXeGPUArrayLengthOptimizationPatterns()`.

## Control Flow

`OptimizeCreateNdDescOp` matches eligible `xegpu.create_nd_tdesc` ops, skips transpose-intent layouts and users with non-identity transposing `load_nd`, computes `arrayLength = FCD / subgroupSize`, narrows the descriptor FCD by that factor, preserves memory-space/boundary/layout metadata, recreates the descriptor using the original source shape and strides, and replaces the old descriptor.

`OptimizeLoadNdOp` matches `xegpu.load_nd` whose tensor descriptor already has array length greater than one. It rejects transpose cases, requires a 2D result, computes the expected stacked shape `[tdesc_non_fcd * array_length, tdesc_fcd]`, and recreates the load with that vector result type if it does not already match.

`UpdateExtractStridedSliceOp` matches extracts from optimized 2D `load_nd` results. When the original FCD offset points past block zero, it remaps memory-layout offsets `[r, c]` to stacked register-layout offsets `[r + (c / width) * height, 0]`, preserving sizes and strides.

## Dependencies

The file depends on vector ops, XeGPU IR, XeGPU transform declarations, XeGPU utilities, Xe2/uArch support, MLIR pattern rewriting, and LLVM small vectors. It relies on XeGPU op builders and type APIs defined in the IR library.

## Integration Points

The patterns are populated into XeGPU transform pipelines through `populateXeGPUArrayLengthOptimizationPatterns()`. They depend on `LoadNdOp` verifier support for stacked 2D array-length shapes and interact with separate transpose peephole logic by explicitly skipping transpose-intent cases.

## Risks

The optimization assumes FCD is a static multiple of subgroup size and currently uses subgroup size as the new FCD. Dynamic or non-multiple FCDs are not optimized. Extract remapping contains an assertion that FCD offsets are block-aligned; malformed IR can crash in assertions rather than fail gracefully. The pass must stay coordinated with transpose peephole rules and any future change to array-length layout conventions.

## Test/build signals

Build signals include successful compilation in `MLIRXeGPUTransforms` with XeGPU uArch utilities linked. Test signals should cover descriptor narrowing, raw integer and memref sources, dynamic shape/stride preservation, load result shape rewriting, already-correct load shape no-op, extract offset remapping for later array blocks, subgroup-size fallback, chip-specific subgroup size, and negative cases for transpose attributes, transpose lane layout, non-2D descriptors, non-multiple FCD, and array length already set.
