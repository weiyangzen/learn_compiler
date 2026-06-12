# Research: sources/llvm-project/mlir/lib/Conversion/ArmSMEToSCF/ArmSMEToSCF.cpp

## Purpose
This file lowers high-level ArmSME tile load/store operations to SCF loops over tile slices. It converts whole-tile memory operations into slice-level ArmSME operations and vector masked loads for nonzero padding cases.

## Important APIs/data structures
The public API is `populateArmSMEToSCFConversionPatterns`. Important helpers are `getMemrefIndices` and the overloaded `createLoadStoreForOverTileSlices`. Main patterns are `TileLoadOpConversion`, `TileLoadOpWithMaskAndPadNonZeroConversion`, and `TileStoreOpConversion`. The pass is `ConvertArmSMEToSCFPass`.

## Control Flow
The shared loop helper computes the number of tile slices from minimum SME slice elements times `vector.vscale`, derives a predicate from an optional `vector.create_mask`, clamps masked row count, and builds an `scf.for` with optional tile iter args. Zero-pad or unmasked tile loads initialize from `arm_sme.zero` or `arm_sme.get_tile`, then loop over slices emitting `arm_sme.load_tile_slice`. Nonzero-pad masked loads loop over all tile slices, combine row and column masks, perform `vector.maskedload` with a broadcast pad vector, and insert each loaded slice into the tile. Tile stores loop over active slices and emit `arm_sme.store_tile_slice`.

## Dependencies
The file depends on Arith, ArmSME IR and utilities, SCF, pass infrastructure, and dialect conversion. It also uses Vector dialect operations such as `vector.create_mask`, `vector.vscale`, `vector.broadcast`, and `vector.maskedload`.

## Integration Points
This pass is an intermediate lowering before ArmSME-to-LLVM conversion. It leaves ArmSME slice operations legal while making `arm_sme.tile_load` and `arm_sme.tile_store` illegal in the conversion target. Later passes can lower `load_tile_slice`, `store_tile_slice`, and `insert_tile_slice` to SME intrinsics.

## Risks
Only rank-2 memref indexing is effectively supported by `getMemrefIndices`, despite helper parameters carrying rank. Mask support requires the mask to be defined by `vector.create_mask`. Zero-pad and nonzero-pad tile loads follow different paths, so changes to padding semantics must update both. The nonzero-pad mask combination uses integer casts and bitwise `andi`; mistakes here would affect row/column predication.

## Test/build signals
Tests should cover unmasked loads, masked zero-pad loads, masked nonzero-pad loads, stores with and without masks, unsupported mask producers, loop bounds clamped by mask row count, memref index adjustment, vertical and horizontal layouts, and legality failure for remaining whole-tile load/store ops. Build success depends on ArmSME dialect and transform linkage.
