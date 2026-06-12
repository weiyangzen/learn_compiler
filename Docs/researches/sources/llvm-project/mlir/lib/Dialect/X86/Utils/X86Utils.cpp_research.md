# Research: sources/llvm-project/mlir/lib/Dialect/X86/Utils/X86Utils.cpp

## Purpose

`X86Utils.cpp` implements shared MLIR X86 utility routines for recognizing VNNI contraction layouts, tracing vector accumulator reads and writes through simple IR structure, shuffling accumulator pairs between flat and packed layouts, and validating paired vector contractions.

## Important APIs/data structures

- `isInVnniLayout()` checks linalg contraction indexing maps and shaped operand types for the expected VNNI layout, optionally constrained by a blocking factor.
- `traceToVectorReadLikeParentOperation()` walks from a value back to a `vector.transfer_read` or `vector.load`, including through `scf.for` init args.
- `traceToVectorWriteLikeUserOperation()` walks from a value forward to a single `vector.transfer_write` or `vector.store`, including through `scf.yield` and `scf.for` results.
- `shuffleAfterReadLikeOp()` packs two accumulator read vectors using fixed masks and redirects contraction/loop uses.
- `shuffleBeforeWriteLikeOp()` applies the inverse-style shuffle before write-like operations and updates write operands in place.
- `validatePairVectorContract()` checks whether two contractions are the matching flat-layout pair needed by X86 packed lowerings.

## Control Flow

VNNI detection first infers contraction dimensions from indexing maps, rejects non-contractions or ranks below three, derives iterator types from the output map, then confirms that the innermost input dimensions are the same reduction iterator, that the split K dimension is also a shared reduction iterator, and that B's next-to-innermost dimension is parallel. It then checks static even VNNI factor, optional blocking factor equality, and matching split-K sizes.

Read tracing repeatedly follows `scf.for` iter-arguments back to init values until it reaches a vector load/transfer-read or fails. Write tracing requires single-use values, accepts vector store/transfer-write terminals, follows `scf.yield` to loop results, follows `scf.for` results, and recursively checks generic result users while stopping at layout-changing shape-cast or shuffle ops.

The shuffle helpers flatten two accumulator vectors, choose masks for 8- or 16-wide layouts and int8 AVX2 cases, emit `vector.shuffle` pairs, shape-cast back, and update only contraction or loop uses for reads or write operands for stores. Pair validation compares shared unit operands, source buffers, shuffle provenance, and constant offset differences equal to the non-unit dimension.

## Dependencies

The file depends on linalg contraction analysis, SCF, vector ops, built-in types, type utilities, MLIR dialect utilities, affine maps, and LLVM `TypeSwitch`. It is compiled into `MLIRX86Utils` by the local CMake file and used by X86 transform sources.

## Integration Points

These helpers are central to `VectorContractBF16ToFMA.cpp`, `VectorContractToPackedTypeDotProduct.cpp`, and `VectorContractToAMXDotProduct.cpp`. They encode the common assumptions those transforms share about VNNI layout, paired flat loads, accumulator traffic, and legal read/write provenance.

## Risks

The utility code deliberately stops at shape-cast and shuffle in tracing, so changes in upstream canonicalization can make otherwise valid contraction patterns stop matching. The hard-coded shuffle masks only cover selected 8- and 16-wide cases. Pair validation requires constant offset differences and can reject dynamic indexing. Because several transforms rely on these helpers for safety before mutating multiple operations, bugs here have broad impact across X86 nanokernel lowerings.

## Test/build signals

Build signals include successful compilation of `MLIRX86Utils` and all transform users. Test signals should cover VNNI map recognition positive and negative cases, tracing through loop iter-args and yields, rejection of multi-use values, accumulator shuffle masks for F32 and i32 widths, and pair validation for shared buffers, shuffled sources, and incorrect offsets.
