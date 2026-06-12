# Research: sources/llvm-project/mlir/lib/Dialect/Vector/Transforms/LowerVectorBitCast.cpp

## Purpose
This file lowers high-rank `vector.bitcast` operations by unrolling leading dimensions until a target rank is reached. It produces simpler bitcasts on smaller subvectors.

## Important APIs/data structures
- `UnrollBitCastOp` rewrites `vector::BitCastOp`.
- `vector::createUnrollIterator(resultType, targetRank)` determines legal leading positions to unroll.
- `ub::PoisonOp` initializes the destination aggregate vector.
- `vector::ExtractOp`, nested `vector::BitCastOp`, and `vector::InsertOp` build the unrolled result.
- `populateVectorBitCastLoweringPatterns` exports the pattern.

## Control Flow
The pattern asks for an unroll iterator. If none is available, it fails without modifying IR. Otherwise, it computes the residual subvector type, creates a poison result, loops over every unrolled leading position, extracts the source slice, bitcasts that slice, inserts it into the result, and replaces the original op.

## Dependencies
It depends on UB ops for poison values, Vector IR, lowering pattern declarations, and Vector utility iteration helpers.

## Integration Points
The exported population hook is called by Vector transform ops and likely pass pipelines that progressively lower Vector operations before target conversion.

## Risks
The transformation stops before unsupported scalable leading dimensions via `createUnrollIterator`. Incorrect `targetRank` choices can leave bitcasts for later lowering or generate many extract/insert operations. Poison initialization is correct only if every lane that matters is inserted.

## Test/build signals
Vector lowering tests should show high-rank bitcasts rewritten into extract/bitcast/insert sequences. Scalable leading dimension cases should fail to match rather than emit invalid IR.
