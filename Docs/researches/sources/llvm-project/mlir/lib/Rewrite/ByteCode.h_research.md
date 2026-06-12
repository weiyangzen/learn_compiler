# Research: sources/llvm-project/mlir/lib/Rewrite/ByteCode.h

## Purpose
Declares the optional PDL bytecode pattern representation, mutable execution state, and interpreter interface used by pattern rewriting.

## Important APIs/data structures
Defines `ByteCodeField`, `ByteCodeAddr`, `PDLByteCodePattern`, `PDLByteCodeMutableState`, and `PDLByteCode::MatchResult`. `PDLByteCode` exposes construction, `getPatterns`, `initializeMutableState`, `match`, and `rewrite`.

## Control Flow
The declared flow is: construct bytecode from a PDL interpreter module, initialize reusable mutable state, run matcher bytecode to collect `MatchResult`s, and run rewriter bytecode for a selected result.

## Dependencies
Depends on `mlir/IR/PatternMatch.h` and, when enabled, PDL interpreter forward declarations plus PDL constraint/rewrite function types.

## Integration Points
Included by `FrozenRewritePatternSet.cpp`, `PatternApplicator.cpp`, and `ByteCode.cpp`. Provides no-op stub classes when PDL pattern matching is disabled.

## Risks
Callers must respect the feature macro: disabled builds compile but PDL matching/rewrite always does nothing or fails. Mutable state must be initialized for the bytecode instance before matching.

## Test/build signals
Both enabled and disabled `MLIR_ENABLE_PDL_IN_PATTERNMATCH` configurations should compile. Enabled tests should validate match/rewrite behavior.
