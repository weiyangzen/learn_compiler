# Research: sources/llvm-project/mlir/lib/Conversion/ArmSMEToLLVM/ArmSMEToLLVM.cpp

## Purpose
This file lowers ArmSME operations to LLVM-level Arm SME intrinsic operations and configures the legality for that conversion. It also allocates SME tiles, handles spilled in-memory tiles with explicit swaps, lowers tile slice operations, outer products, zeroing, and streaming vector length queries.

## Important APIs/data structures
Public APIs include `configureArmSMEToLLVMConversionLegality`, `populateArmSMEToLLVMConversionPatterns`, and `createConvertArmSMEToLLVMPass`. Important helpers are `createLoadTileSliceIntrinsic`, `createStoreTileSliceIntrinsic`, `getTileIdOrError`, `createAllocaForTile`, `getOrCreateAllocaForTile`, `ConvertArmSMESpillsAndFillsToLLVM`, `ConvertArmSMEOpToLLVMPattern`, and `mergeConsecutiveTileZerosInBlock`. Conversion patterns handle `ZeroOp`, load/store/insert/extract tile slices, outer products and widening outer products, and `StreamingVLOp`.

## Control Flow
The pass first calls `arm_sme::allocateSMETiles`, configures an LLVM conversion target, populates patterns, applies partial conversion, merges consecutive zero intrinsics, then walks the function to reject unexpected remaining operations that use SME tile types. In-memory tile operations receive high-benefit spill/fill conversion: an alloca is created per virtual tile, tile zero is used as a temporary hardware tile, and full tile swaps are inserted before and after the operation. Regular patterns emit specific `arm_sme.intr.*` operations based on tile element size and horizontal/vertical layout while preserving SSA dataflow with pseudo tile ops where needed.

## Dependencies
The file depends on LLVM common conversion target and pattern utilities, Arith, ArmSME IR/transforms/utils, ControlFlow, LLVM dialect, MemRef, Vector, pass infrastructure, dialect conversion, and LLVM `ScopeExit`.

## Integration Points
This conversion expects earlier ArmSME and SCF lowering to have exposed tile slice operations where appropriate. It integrates with ArmSME tile allocation and later LLVM lowering/codegen that recognizes `arm_sme.intr.*` ops. The legality function allows generated intrinsic ops plus temporary pseudo ops such as `arm_sme.get_tile`, `arm_sme.copy_tile`, and `UnrealizedConversionCastOp`.

## Risks
Tile IDs must be allocated before conversion; missing IDs fail patterns. In-memory tile support is intentionally naive and emits full swaps, which is correct but potentially expensive. The zero-mask logic does not cover unsupported tile kinds. Outer product support is limited by element types, tile shapes, combining kind, and target feature TODOs. The final walk can fail if any unexpected operation still carries an SME tile type. Pseudo ops are legal only as temporary artifacts and must be eliminated before final code generation.

## Test/build signals
Tests should cover tile allocation success and failure, load/store slice intrinsic selection by element size and layout, insert/extract slice lowering, zero mask generation and zero merging, in-memory tile spill/fill insertion, outer product variants, streaming vector length scaling, and post-conversion rejection of remaining tile-typed operations. Build signals include successful linkage with ArmSME transforms and LLVM common conversion.
