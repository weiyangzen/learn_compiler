# Research: sources/llvm-project/mlir/lib/Dialect/XeGPU/Utils/XeGPUUtils.cpp

## Purpose
This file implements shared XeGPU utility routines for layout discovery, temporary layout propagation, distributed vector type computation, SCF structural type conversion, vector tiling/reassembly, reduction lowering, target chip lookup, and small layout/shape predicates. It supports XeGPU transform passes that need consistent layout metadata and subgroup/lane distribution behavior.

## Important APIs/data structures
- `flattenValues` converts one-to-N adaptor value ranges into a flat vector.
- `getDistributedVectorType` and `getDistVecTypeBasedOnLaneLayout` compute vector types after lane/subgroup distribution.
- `getDistributeLayoutAttr`, `setDistributeLayoutAttr`, `getTemporaryLayout`, and `setTemporaryLayout` read/write layout metadata from anchor ops, operands, results, tensor descriptor types, and temporary attributes named `layout_operand_N` or `layout_result_N`.
- `extractVectorsWithShapeFromValue` and `createVectorWithShapeFromValues` tile vectors and reassemble tiled vectors.
- `doSCFStructuralTypeConversionWithTensorType` converts SCF-carried vectors through ranked tensors so layout encoding can guide one-to-N vector conversion.
- `addElementwise`, `addWithRightAligned`, `getLargestDivisor`, `subgroupReduction`, `lowerToVectorReductions`, `lowerCrossLaneReductionToShuffles`, and `createReductionNeutralValue` provide arithmetic, indexing, and reduction helpers.
- `requirePacked`, `requireTranspose`, `matchUnitDimExpansion`, and `matchSplitDimExpansion` encode layout/shape predicates.

## Control Flow
Layout access first prefers permanent layout interfaces for anchor ops such as DPAS, DPAS-MX, convert-layout, store, gather, and scatter, then falls back to temporary attributes. Block arguments can recover layout from tied loop init operands. `setDistributeLayoutAttr` similarly updates permanent anchor layout fields when possible and otherwise writes temporary attributes without overwriting an existing one.

`doSCFStructuralTypeConversionWithTensorType` runs in three phases. It converts vectors to ranked tensors for SCF structural ops, walks unrealized casts to attach XeGPU layout encodings to tensor types and update loop/while/yield result types, then converts encoded tensors back to vectors using the caller-provided converter and materialization casts. The internal cast pattern forwards vector-to-tensor casts and recreates tensor-to-vector casts over flattened one-to-N adaptor inputs.

Reduction helpers either lower slices to vector reductions or implement subgroup-wide reductions via `gpu.shuffle` XOR steps. Shape helpers use static tile ranges and vector extract/insert/shape_cast operations.

## Dependencies
The file depends on XeGPU IR/layout attributes, GPU dialect operations, XeVM target attributes, SCF conversion patterns, loop-like interfaces, vector and arith builders, indexing utilities, and Intel Xe2 uArch definitions.

## Integration Points
XeGPU passes use these helpers to recover and remove temporary layouts, split vectors across subgroups, maintain SCF loop-carried types, lower reductions, query target chip strings from `gpu.module` target attributes, and decide packed/transpose requirements. The workgroup-to-subgroup pass in this work item is a direct consumer.

## Risks
Temporary layout attributes are intentionally non-overwriting, so the first writer wins; incorrect early propagation can persist. Some anchor handling is op-specific and incomplete by design, especially around gather/scatter chunk layouts. `doSCFStructuralTypeConversionWithTensorType` mutates block argument and result types while walking unrealized casts, so malformed casts or unsupported dynamic tensors can leave partial conversions. Reduction helpers assert assumptions about rank and leading unit dimensions. `requireTranspose` has a target-name condition that uses conjunctions, making the unsupported-target branch effectively unreachable unless a name matches all listed strings.

## Test/build signals
Build coverage is via `MLIRXeGPUUtils`. Tests should exercise layout lookup for anchor ops and temporary attrs, SCF loops/while ops with vector iter args, vector tiling/reassembly, distributed vector type failures for unsupported ranks/layouts, subgroup shuffle reductions, neutral values for all combining kinds, chip extraction from XeVM target attrs, and shape expansion predicates.
