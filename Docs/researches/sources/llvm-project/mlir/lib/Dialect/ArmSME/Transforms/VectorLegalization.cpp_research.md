# Research: sources/llvm-project/mlir/lib/Dialect/ArmSME/Transforms/VectorLegalization.cpp

## Purpose

`VectorLegalization.cpp` legalizes vector IR so it can lower to ArmSME. It decomposes vectors that are multiples of SME tile shapes into one or more SME-sized vectors, rewrites transfer operations, outer products, constants, masks, and problematic transposes, and handles selected scalable-column transfers with explicit loops.

## Important APIs/data structures

- `mlir::arm_sme::createVectorLegalizationPass()` creates the pass.
- `VectorLegalizationPass` sets up a one-to-N `TypeConverter`, preprocessing rewrite patterns, and a partial conversion target.
- `SMESubTile` records a decomposed tile's row, column, and SME tile type.
- Helpers include `addConstantScalableOffset`, `getSMESubTileIndices`, `isSupportedMaskOp`, `extractSMEMask`, `decomposeToSMETiles`, and `getNumberOfSMETilesForVectorType`.
- Decomposition patterns include `LegalizeArithConstantOpsByDecomposition`, `LegalizeVectorOuterProductOpsByDecomposition`, `LegalizeMaskedVectorOuterProductOpsByDecomposition`, `LegalizeTransferReadOpsByDecomposition`, `LegalizeTransferWriteOpsByDecomposition`, and `LegalizeMultiTileTransferWriteAsStoreLoop`.
- Preprocessing/fixup patterns include `FoldExtractFromVectorOfSMELikeCreateMasks`, `LiftIllegalVectorTransposeToMemory`, `LowerIllegalTransposeStoreViaZA`, and `LowerColumnTransferReadToLoops`.

## Control Flow

The pass first applies greedy preprocessing patterns. These fold mask extracts, lift unsupported scalable/fixed transposes through memory, lower unsupported transpose stores by staging through ZA, and lower scalable column reads to scalar `memref.load` loops.

It then configures a type converter that splits vector types whose shapes are multiples of SME tiles into multiple legal SME tile vector results. Conversion patterns rewrite splat constants to repeated SME tile constants, outer products to per-subtile outer products with extracted slices and masks, transfer reads/writes to per-subtile transfers, and selected multi-tile writes to a single slice loop. Function, call, return, and SCF structural type conversions propagate the decomposed types through surrounding IR. A partial conversion marks unknown ops legal only when their types are legal under the converter.

## Dependencies

The file depends on Arith, ArmSME IR and utilities, Func conversion utilities, Index dialect, MemRef, SCF and SCF conversion patterns, Vector utilities, dialect conversion, and greedy rewrite infrastructure. It uses ArmSME type helpers such as `isMultipleOfSMETileVectorType`, `getSMETileTypeForElement`, and `getSMETileSliceMinNumElts`.

## Integration Points

This pass sits before ArmSME-specific lowering and tile allocation. It prepares vector operations so later ArmSME lowering sees legal tile-sized values. It also connects to generic function/call/return/SCF conversion so decomposed one-to-N values can cross region and function boundaries.

## Risks

The legalization intentionally supports only selected masks, primarily no mask or `vector.create_mask`; unsupported mask sources fail to match. Transfer rewrites require permutation maps, and several paths do not support tensor semantics or transposed multi-tile store loops. The transpose workarounds assume specific rank-2 shapes and legal/illegal vector layout relationships. The column-read loop currently ignores some masked/in-bounds refinements noted by TODOs, so expanding it requires care around padding and out-of-bounds behavior.

## Test/build signals

Build signals include successful compilation against ArmSME, Vector, SCF, MemRef, Index, and dialect conversion libraries. Test signals include FileCheck coverage for large-tile decomposition, mask extraction, masked and unmasked outer products, transfer read/write decomposition, multi-tile store loops, illegal transpose load/store rewrites, scalable column read loops, and pass failures for unsupported masks, tensor semantics, and invalid maps.
