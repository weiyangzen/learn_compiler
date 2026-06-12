# Research: sources/llvm-project/mlir/lib/Rewrite/ByteCode.cpp

## Purpose
Implements generation and execution of bytecode for PDL interpreter patterns used by MLIR rewrite infrastructure.

## Important APIs/data structures
`PDLByteCodePattern` wraps pattern metadata and rewriter address. `PDLByteCodeMutableState` stores per-run memory, range memory, loop indices, and dynamic benefits. `OpCode` enumerates matcher/rewriter instructions. `Generator` lowers `pdl_interp` operations into matcher and rewriter bytecode. `ByteCodeExecutor` interprets bytecode against `PatternRewriter`.

## Control Flow
Construction-time generation allocates memory indices, emits matcher and rewriter bytecode, records pattern metadata, and stores external constraint/rewrite function tables. Matching initializes slot 0 with the root operation, executes matcher bytecode, records matches, and sorts by benefit. Rewriting copies recorded match inputs into memory, executes the selected rewriter bytecode, and handles failable native rewrite recovery.

## Dependencies
Depends on `ByteCode.h`, MLIR liveness, PDL/PDLInterp dialects, builtins, region graph traits, LLVM interval maps, traversal utilities, type switches, debug logging, and pattern rewriting APIs.

## Integration Points
Used by `FrozenRewritePatternSet` to hold compiled PDL patterns and by `PatternApplicator` to interleave PDL pattern matches with native rewrite patterns.

## Risks
The interpreter is pointer-heavy and relies on correct lifetime management for ranges copied into match state and mutable state. Bytecode field sizes are finite (`uint16_t` fields, `uint32_t` addresses), so very large generated programs or memory index sets could exceed assertions. Native constraint/rewrite functions must return exactly the expected result count and kind.

## Test/build signals
PDL rewrite tests should cover generated operations, loops, switches, external constraints/rewrites, dynamic ranges, failed rewrites, and benefit ordering. The file only builds when `MLIR_ENABLE_PDL_IN_PATTERNMATCH` is enabled.
