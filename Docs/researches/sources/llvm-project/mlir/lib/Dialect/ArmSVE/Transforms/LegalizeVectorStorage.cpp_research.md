# Research: sources/llvm-project/mlir/lib/Dialect/ArmSVE/Transforms/LegalizeVectorStorage.cpp

## Purpose

`LegalizeVectorStorage.cpp` rewrites SVE vector memory operations so loads, stores, and allocas use LLVM-legal storage forms. It widens small scalable predicate masks to `svbool` for memory, inserts ArmSVE predicate conversion ops, relaxes alloca alignment for scalable vectors, and collapses selected transfer reads with non-trailing scalable dimensions.

## Important APIs/data structures

- `mlir::arm_sve::populateLegalizeVectorStoragePatterns(RewritePatternSet &)` registers all rewrite patterns.
- `mlir::arm_sve::createLegalizeVectorStoragePass()` creates the pass.
- `kSVELegalizerTag` marks temporary `UnrealizedConversionCastOp`s introduced by this pass.
- `isSVEMaskType(VectorType)` identifies small storable-illegal SVE predicate masks.
- `widenScalableMaskTypeToSvbool(VectorType)` changes the trailing scalable mask dimension to 16.
- Allocation and cast patterns include `LegalizeSVEMaskAllocation<memref::AllocaOp>`, `LegalizeSVEMaskAllocation<memref::AllocOp>`, and `LegalizeSVEMaskTypeCastConversion`.
- Memory patterns include `LegalizeSVEMaskStoreConversion`, `LegalizeSVEMaskLoadConversion`, and `LegalizeTransferRead`.
- `RelaxScalableVectorAllocaAlignment` sets explicit alignments for scalable-vector allocas.

## Control Flow

The pass greedily applies rewrite patterns. Small predicate allocas/allocs are cloned with widened `svbool` element types and a tagged unrealized conversion back to the original type. Type casts, stores, and loads look through the tagged conversion to operate on the widened memref, adding `arm_sve.convert_to_svbool` or `arm_sve.convert_from_svbool` as needed.

`LegalizeTransferRead` handles unmasked memref transfer reads whose vector has exactly one scalable dimension that is not already trailing. It verifies minor-identity maps, contiguous collapsible memref dimensions, matching static dimensions, and in-bounds collapsed dimensions, then emits `memref.collapse_shape`, a transfer read of the collapsed vector type, and `vector.shape_cast` back to the original type. After greedy rewriting, a conversion target rejects any remaining tagged unrealized conversions, making incomplete legalization a pass failure.

## Dependencies

The file depends on ArmSVE IR and pass declarations, Func, MemRef, Vector dialects, greedy rewrite infrastructure, `UnrealizedConversionCastOp`, and MLIR conversion target utilities.

## Integration Points

This pass prepares ArmSVE-related vector storage before LLVM lowering. It pairs with ArmSVE LLVM export legalization because the inserted `convert_to_svbool` and `convert_from_svbool` ops are later converted to LLVM intrinsics. It also protects later stack-frame lowering by adding explicit scalable alloca alignment.

## Risks

Tagged unrealized conversions are temporary and must be fully removed; remaining tags intentionally fail the pass. Mask storage legalization only handles predicate masks with a single trailing scalable dimension smaller than 16. Transfer-read collapsing rejects masked transfers, non-minor-identity maps, non-contiguous memrefs, dynamic or mismatched collapsed dimensions, and out-of-bounds collapsed dimensions. Alignment choices are hard-coded to 2 for predicates and 16 for other scalable vectors.

## Test/build signals

Build signals include successful generation of ArmSVE pass definitions and linking with MemRef and Vector dialects. Test signals include rewrites for predicate alloc/load/store/type_cast, alloca alignment insertion, complete removal of tagged unrealized conversions, successful collapsed transfer reads, and negative tests for unsupported masks, maps, and non-contiguous memory.
