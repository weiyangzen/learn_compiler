# Research: sources/llvm-project/mlir/lib/Dialect/XeGPU/Transforms/XeGPUVectorLinearize.cpp

## Purpose

`XeGPUVectorLinearize.cpp` defines the `XeGPUVectorLinearizePass`, which progressively lowers and linearizes multidimensional vector operations into forms based on 1D vectors. It prepares XeGPU-generated vector IR for later lowering by first simplifying complex vector operations, then unrolling vector load/store slices, and finally applying MLIR vector linearization through dialect conversion.

The file is small but important as a sequencing pass: vector broadcast, gather, transpose, load/store unroll, SCF structural type conversion, and vector linearization must run in the right order.

## Important APIs/data structures

- `XeGPUVectorLinearizePass` is generated from `xegpu::impl::XeGPUVectorLinearizeBase`.
- `vector::populateVectorBroadcastLoweringPatterns`, `populateVectorGatherLoweringPatterns`, and `populateVectorGatherToConditionalLoadPatterns` provide progressive vector lowering.
- `vector::populateVectorTransposeLoweringPatterns(..., vector::VectorTransposeLowering::Shuffle16x16)` lowers vector transposes, falling back to shuffle-like lowering for non-16x16 sizes.
- `vector::UnrollVectorOptions` is configured with a native-shape callback for `vector.load` and `vector.store`.
- `vector::populateVectorUnrollPatterns` unrolls multidimensional vector loads/stores.
- `TypeConverter`, `ConversionTarget`, `vector::populateForVectorLinearize`, `vector::populateVectorLinearizeBasePatterns`, and `vector::populateVectorLinearizeShuffleLikeOpsPatterns` drive the final linearization conversion.
- `scf::populateSCFStructuralTypeConversionsAndLegality` keeps SCF region/block types consistent after vector type conversion.

## Control Flow

`runOnOperation()` runs three ordered rewrite phases.

First, it greedily lowers vector broadcast and gather operations and lowers vector transposes using the `Shuffle16x16` strategy. If greedy pattern application fails, the pass signals failure immediately.

Second, it configures vector unrolling for `vector::LoadOp` and `vector::StoreOp`. The native-shape callback only handles vector load/store operations with rank at least two. For a source vector shape `<d1 x d2 x ... x dk>`, it returns a native shape `<1 x 1 x ... x dk>`. This causes vector load/store operations to be split into slices that preserve the innermost dimension and unroll all outer dimensions.

Third, it creates a fresh `TypeConverter`, pattern set, and conversion target for vector linearization. It populates base vector linearization patterns, shuffle-like vector linearization patterns, and SCF structural type conversions, then applies partial conversion to the current operation. Failure in this final conversion also signals pass failure.

## Dependencies

The file depends on SCF IR and SCF transform patterns, Vector IR and vector lowering/linearization pattern headers, XeGPU IR and pass declarations, MLIR pass infrastructure, dialect conversion, greedy pattern rewriting, and LLVM debug utilities.

It is listed in the `MLIRXeGPUTransforms` CMake library and links through the library's Vector/SCF/Transform dependencies.

## Integration Points

- Intended to run after XeGPU transformations have produced vector operations that may still be multidimensional.
- Feeds later lowering stages by reducing vector operation rank and converting structural types in SCF regions.
- Relies entirely on upstream MLIR vector and SCF pattern population APIs; this file contributes pass sequencing and the load/store native-shape policy rather than custom rewrite classes.
- The pass is generated and registered through the XeGPU pass infrastructure included from `Passes.h.inc`.

## Risks

- The pass performs greedy lowering before type conversion. If earlier phases introduce forms not accepted by later vector linearization, failure occurs in a later phase and can be harder to attribute.
- Load/store unrolling only recognizes `vector::LoadOp` and `vector::StoreOp`; other operations carrying multidimensional vectors depend on the final vector linearization patterns.
- The native shape keeps the full innermost dimension, so targets expecting a smaller innermost native width need a different policy.
- `applyPartialConversion` allows unknown or already-legal operations to remain. Test coverage needs to check the intended vector ops are actually linearized.
- Transpose lowering is fixed to `Shuffle16x16`; non-16x16 support depends on upstream fallback behavior.

## Test/build signals

- Build coverage is through the `MLIRXeGPUTransforms` library entry for `XeGPUVectorLinearize.cpp`.
- Tests should verify ordered effects: broadcast/gather/transpose lowering first, vector load/store unrolling into `<1 x ... x last-dim>` slices, and final 1D vector type conversion.
- FileCheck signals should include absence of high-rank vector loads/stores after the pass, expected `vector.extract`/`vector.insert` or unrolled load/store slices, and SCF block/result type updates when vectors cross region boundaries.
- Negative tests should exercise unsupported vector operations, conversion failure paths, and rank-1 load/store cases that should remain untouched by the native-shape callback.
