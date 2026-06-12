# Research: sources/llvm-project/mlir/lib/Dialect/XeGPU/Transforms/XeGPUPeepHoleOptimizer.cpp

## Purpose

This file implements the `xegpu-optimize-peephole` pass. It performs targeted XeGPU rewrites for hardware-friendly block load transpose cases and decomposes certain two-dimensional vector reductions. The pass is restricted to supported PVC and BMG targets.

The main transpose optimization rewrites tensor descriptor element type and layout when a transposed block load of sub-32-bit elements can be represented as a wider integer load with lane data `[1, 1]`. The load result is then rebuilt with smaller hardware-supported load operations and bitcast back to the original vector type.

## Important APIs/data structures

- `getMaybeLaneData` and `getMaybeLaneLayout`: extract 2D lane metadata from tensor descriptor layouts.
- `canBeOptimizedForTranspose`: detects transposed lane layout with multi-element inner lane data on element types narrower than 32 bits.
- `tryOptimize`: queries the target `Subgroup2DBlockLoadInstruction` for supported transpose width/height/count parameters and returns a rewritten `TensorDescType` when possible.
- `convertToValue` and `divideByConstant`: normalize `OpFoldResult` values and adjust dynamic offsets, sizes, and strides.
- `generateLoads`: emits one or more `xegpu::LoadNdOp` operations over the optimized tensor descriptor and inserts their results into an accumulator vector.
- `XeGPUCreateNdDescOpPattern`: rewrites `xegpu.create_nd_tdesc` with adjusted element type, shape, strides, and source pointer representation.
- `XeGPULoadNdDescOpPattern`: rewrites matching `xegpu.load_nd` operations, adjusts offsets, emits hardware-sized loads, handles array length splitting, and bitcasts back.
- `VectorExtractOpPattern`: removes vector extracts made unnecessary after array-length load splitting.
- `MultiRed2dOpPattern`: decomposes a 2D `vector.multi_reduction` into two 1D reductions and optionally inserts `xegpu.convert_layout` to bridge layout contracts.
- `xegpu::populateXeGPUPeepHoleOptimizerPatterns`: public pattern population hook.

## Control Flow

The pass scans `gpu.func` operations for a supported chip string (`pvc` or `bmg`) and exits early for unsupported targets. It first applies array-length optimization patterns, then configures a dialect conversion target where `xegpu.create_nd_tdesc`, `xegpu.load_nd`, selected `vector.extract`, and subgroup-layout 2D `vector.multi_reduction` operations are dynamically illegal when the peephole applies.

For create/load transpose optimization, conversion changes the tensor descriptor type first. The load pattern observes the converted operand type through the adaptor, divides the last offset by the original inner lane data, generates one or more narrower/wider hardware-supported loads, and bitcasts the assembled vector back to the original result type. Temporary layouts are attached to inserted slice and bitcast results so later layout cleanup remains consistent.

For 2D reduction, the pattern picks an intra-lane dimension and cross-lane dimension based on lane layout when possible. It emits a neutral value for the first reduction, performs two 1D reductions, and inserts `xegpu.convert_layout` if the natural post-decomposition layout differs from the original propagated result layout.

After partial conversion, the pass applies an empty greedy rewrite for folding and removes temporary layout attributes.

## Dependencies

The file depends on arith, memref, SCF structural conversion patterns, vector IR, XeGPU IR, XeGPU transform helpers, layout utilities, XeGPU utilities, and XeGPU uArch instruction descriptions for Intel PVC/BMG-like targets. It relies on dialect conversion for one-to-N adaptation and on canonicalization/folding after rewrites.

## Integration Points

- Registered as `xegpu-optimize-peephole` through generated pass definitions.
- Exposes `populateXeGPUPeepHoleOptimizerPatterns` for reuse in other pipelines or tests.
- Runs after layout propagation has made lane layout/data visible and before lowerings that expect hardware-friendly tensor descriptor forms.
- Calls `populateXeGPUArrayLengthOptimizationPatterns` first because array-length rewrites must precede transpose descriptor optimization.
- Leaves `xegpu.convert_layout` legal and may create new convert-layout bridges for reduction rewrites.

## Risks

- The pass asserts that optimized create descriptor ops target PVC or BMG; unsupported chip metadata is handled at pass entry but malformed nested cases can still expose assumptions.
- The transpose optimization expects row-major memory with constant inner stride equal to one.
- `tryOptimize` currently requires transpose hardware count support to be exactly one, limiting array-length or count variants.
- Offset, stride, and shape division assumes the inner lane data factor divides the relevant dimensions.
- The 2D reduction pattern assumes a valid subgroup layout when using `getReductionDimOrder`; missing layout on an illegal reduction would assert.
- Temporary layout correctness is important because later passes may not rerun full propagation after peephole rewrites.

## Test/build signals

The primary visible test is `sources/llvm-project/mlir/test/Dialect/XeGPU/peephole-optimize.mlir`, invoked with `--xegpu-optimize-peephole --canonicalize --cse`. Build signals include compiling this pass with uArch interfaces and generated pass declarations. Useful regression coverage includes PVC/BMG gating, row-major rejection, array-length load splitting, transpose descriptor type conversion, vector extract removal, 2D reduction decomposition, and convert-layout bridge insertion.
