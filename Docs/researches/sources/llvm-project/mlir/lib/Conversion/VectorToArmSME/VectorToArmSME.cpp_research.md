# Research: sources/llvm-project/mlir/lib/Conversion/VectorToArmSME/VectorToArmSME.cpp

## Purpose

This file implements rewrite patterns that lower selected Vector dialect operations to ArmSME and, for one predicate-selection case, ArmSVE operations. It focuses on scalable 2-D SME tile vector types accepted by `arm_sme::isValidSMETileVectorType`.

The conversions cover tile loads/stores, broadcasts, transposes, outer products, tile slice extraction/insertion, tile printing, transfer-write folding, and scalable mask extraction.

## Important APIs/data structures

- `TransferReadToArmSMELowering` and `TransferWriteToArmSMELowering`: convert 2-D vector transfers over memrefs to `arm_sme.tile_load` and `arm_sme.tile_store`, using horizontal or vertical layout based on the permutation map.
- `VectorLoadToArmSMELowering` and `VectorStoreToArmSMELowering`: directly lower `vector.load` and `vector.store` of valid SME tile vector types.
- `BroadcastOpToArmSMELowering`: broadcasts scalar, 0-D vector, or 1-D vector values across every tile slice using `arm_sme.insert_tile_slice` in a loop created by `createLoopOverTileSlices`.
- `TransposeOpToArmSMELowering`: folds a transpose into a defining transfer read when possible, otherwise stores the tile to a dynamic alloca and reloads it vertically.
- `VectorOuterProductToArmSMELowering`: converts `vector.outerproduct` to `arm_sme.outerproduct`, optionally decomposing a `vector.create_mask` result mask into operand masks.
- `VectorExtractToArmSMELowering` and `VectorInsertToArmSMELowering`: map 2-D tile element/slice access to `arm_sme.extract_tile_slice` and `arm_sme.insert_tile_slice`.
- `VectorPrintToArmSMELowering`: lowers tile printing to a loop that prints each extracted row as a 1-D vector.
- `FoldTransferWriteOfExtractTileSlice`: replaces a transfer write of an extracted tile slice with `arm_sme.store_tile_slice`.
- `ExtractFromCreateMaskToPselLowering`: lowers extraction from a 2-D scalable mask built by `vector.create_mask` to `arm_sve.psel`.
- `populateVectorToArmSMEPatterns`: public pattern registration entry point.

## Control Flow

The file defines independent greedy rewrite patterns. Each pattern first checks whether the source operation uses a valid SME tile vector type, compatible memref operands where needed, and supported maps or masks.

Transfer reads and writes reject out-of-bounds dimensions and require permutation maps. Identity maps are interpreted as horizontal tile slice layout; the 2-D transpose map is interpreted as vertical layout. Read padding is only forwarded when a mask is present.

Broadcasts create a 1-D tile slice value, allocate or obtain an initial tile with `arm_sme.get_tile`, then iterate over tile slices and insert the same slice into each row or column. Transposes prefer to rewrite the producer transfer read's permutation map in place when it has one use; otherwise they materialize through a dynamically sized memref based on `vector.vscale` and the tile base dimension.

Outer products reject AXPY-style RHS scalar forms and non-ADD combining kinds. Masked outer products are supported only when the mask is produced by `vector.create_mask`, from which row and column masks are synthesized.

Extract and insert operations split 2-D tile access into slice-level SME operations plus ordinary vector extract/insert for the innermost element. Print lowering creates an `scf.for` over scalable tile rows. Transfer-write folding recognizes `arm_sme.extract_tile_slice` producers and replaces the write with a tile-slice store, synthesizing an all-true mask when needed.

## Dependencies

The implementation uses ArmSME IR and utility helpers, ArmSVE IR for `psel`, MemRef for temporary allocas, Vector ops, Arith constants and arithmetic, SCF loops, builtin vector types, affine maps, and LLVM casting utilities.

## Integration Points

- Public entry point: `mlir::populateVectorToArmSMEPatterns`.
- Pass wrapper: `VectorToArmSMEPass.cpp` calls this population function.
- ArmSME integration is through tile operations: `TileLoadOp`, `TileStoreOp`, `GetTileOp`, `InsertTileSliceOp`, `ExtractTileSliceOp`, `OuterProductOp`, and `StoreTileSliceOp`.
- ArmSVE integration is limited to `arm_sve::PselOp` for scalable mask slice selection.
- The patterns expect other vector canonicalization/lowering passes to handle unsupported vector ranks, non-scalar broadcasts, and complex masks.

## Risks

- Transfer lowering rejects out-of-bounds cases, non-memref sources/destinations, and non-permutation maps.
- Transpose fallback uses memory and is explicitly marked as expensive; performance depends on earlier rewrites folding transposes into tile loads.
- Mask decomposition for outer products only recognizes `vector.create_mask`.
- Extract/insert logic assumes valid 2-D tile positions and leaves scalar/slice details to ordinary vector operations.
- `ExtractFromCreateMaskToPselLowering` only accepts 2-D fully scalable masks with dimensions that fit SVE predicate-size constraints.

## Test/build signals

Tests should cover identity and transpose transfer maps, masked and unmasked tile loads/stores, scalar and 1-D broadcasts, transpose folding versus memory fallback, outer product lowering with decomposed masks, extract/insert element and slice forms, tile print loop generation, transfer-write-of-slice folding, and `vector.create_mask` extraction to `arm_sve.psel`.
