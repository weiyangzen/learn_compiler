# Research: sources/llvm-project/mlir/lib/Query/Matcher/MatchFinder.cpp

## Purpose
This file implements match collection and source-location reporting for MLIR query matchers.

## Important APIs/data structures
Key APIs are `MatchFinder::MatchResult`, `MatchFinder::collectMatches`, two overloads of `printMatch`, and `flattenMatchedOps`. Important data structures include `DynMatcher`, `llvm::SetVector<Operation *>`, `QuerySession`, `FileLineColLoc`, and `llvm::SourceMgr`.

## Control Flow
`collectMatches` walks every operation under a root. It first checks a direct matcher result; if that fails, it checks a matcher overload that can populate bound operations in temporary storage. Matches are recorded as root operation plus matched operations, and temporary storage is cleared after each suboperation. `printMatch` finds file/line/column locations and emits notes through the query session source manager, optionally naming a binding.

## Dependencies
The file depends on `mlir/Query/Matcher/MatchFinder.h`, MLIR operation walking, file locations, and LLVM source manager diagnostics exposed by query session headers.

## Integration Points
Top-level query commands use `collectMatches` to evaluate parsed `DynMatcher` instances over loaded IR and use `printMatch` to show source positions for matches and bindings.

## Risks
Operations without `FileLineColLoc` produce no printed location. The matching logic tries direct match before bound-operation match, so matcher behavior may differ depending on whether bindings are requested. `flattenMatchedOps` can duplicate operations if different results bind the same operation.

## Test/build signals
Tests should cover direct matches, bound matches, nested operation walking, missing locations, binding diagnostics, and flattened result behavior. Build validates query session and matcher header integration.
