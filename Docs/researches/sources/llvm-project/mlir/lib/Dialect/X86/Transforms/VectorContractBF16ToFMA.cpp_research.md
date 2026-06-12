# Research: sources/llvm-project/mlir/lib/Dialect/X86/Transforms/VectorContractBF16ToFMA.cpp

## Purpose

`VectorContractBF16ToFMA.cpp` defines the X86 rewrite pattern that lowers narrow BF16 `vector.contract` outer products into BF16 packed-load/broadcast X86 AVX operations plus `vector.fma`. It handles both already-packed VNNI layout and a flat two-contract layout that must be paired and shuffled around accumulator reads and writes.

## Important APIs/data structures

- `VectorContractBF16ToFMA` is an `OpRewritePattern<vector::ContractionOp>`.
- `validateVectorContractOperands()` accepts only `vector.transfer_read` or `vector.load` inputs from memrefs, with in-bounds minor-identity transfer reads, trailing contiguous memref dimensions, and zero VNNI innermost offset when VNNI is used.
- `getSubviewFromVectorInput()` creates the `memref.subview` operands consumed by `x86.avx.bcst_to_f32.packed`, `x86.avx.cvt.packed.odd.indexed_to_f32`, and `x86.avx.cvt.packed.even.indexed_to_f32`.
- Shared X86 utilities used here include `isInVnniLayout()`, `validatePairVectorContract()`, `traceToVectorReadLikeParentOperation()`, `traceToVectorWriteLikeUserOperation()`, `shuffleAfterReadLikeOp()`, and `shuffleBeforeWriteLikeOp()`.
- The public entry point is `x86::populateVectorContractBF16ToFMAPatterns()`.

## Control Flow

The pattern first filters for ADD contractions whose lhs element type is BF16 and whose accumulator is an F32 vector. It detects VNNI layout with blocking factor 2, validates that exactly one non-unit output dimension is present and has length 4 or 8, then checks lhs/rhs load provenance and memref layout.

For VNNI, it identifies the unit and non-unit operands, builds one or two subviews for the unit operand, converts odd BF16 packed elements to F32, performs an FMA, converts even elements, performs a second FMA, shape-casts back to the original accumulator shape, and replaces the contract.

For flat layout, it searches later in the block for a matching paired contraction. The pair must share the unit operand, share the non-unit source buffer, and differ by the non-unit offset. Before replacing either contract, it shuffles accumulator reads into packed order and shuffles final writes back to flat order, then lowers the first contract to the even conversion path and the pair to the odd conversion path.

## Dependencies

This file depends on MLIR memref, SCF, vector, X86 dialect ops, pattern rewrite infrastructure, dominance headers, and greedy rewrite driver support. It relies on X86 utility code for VNNI layout recognition, tracing through read/write-like vector operations, and pair validation. The generated IR uses `memref.subview`, `vector.shape_cast`, `vector.fma`, and X86 AVX packed BF16 conversion/broadcast ops.

## Integration Points

The pattern is populated by X86 transform pipelines through `populateVectorContractBF16ToFMAPatterns()`. It cooperates with the packed dot-product and AMX lowering paths by using the same X86 utility conventions for VNNI layout, paired flat contracts, and accumulator shuffling. It assumes upstream vectorization produces the specific outer-product shapes and downstream lowering can handle the X86 AVX packed BF16 operations.

## Risks

The rewrite is shape- and layout-sensitive; unsupported ranks, dynamic/strided memrefs, non-identity transfer maps, or non-zero VNNI offsets silently fail to match. Flat layout rewriting mutates two contracts and their surrounding accumulator traffic, so incorrect pair detection or ordering checks could corrupt the accumulator layout. The code assumes specific non-unit lengths and hard-coded even/odd packed semantics, which leaves little tolerance for new vector widths without corresponding updates.

## Test/build signals

Build signals include successful compilation of `MLIRX86Transforms` with the X86 utils library available. Test signals should include MLIR rewrite tests for BF16 VNNI and flat layouts, pair-missing negative cases, transfer-read bounds/permutation failures, non-contiguous memref failures, and checks that resulting IR contains the expected packed BF16 conversion, broadcast, FMA, and accumulator shuffle operations.
