# Research: sources/llvm-project/mlir/include/mlir/Query/Matcher/MatchFinder.h

## Purpose
This header declares `MatchFinder`, the component that traverses MLIR IR, applies a dynamic matcher, collects match results, and prints matched operations for query output.

## Important APIs/Data Structures
- `MatchFinder::MatchResult` stores the root operation that matched and a vector of operations captured by the matching environment.
- `collectMatches(Operation *root, DynMatcher matcher)` traverses from a root operation and returns all matches.
- `printMatch` overloads print matched operations, optionally labeled with a binding such as `"root"`.
- `flattenMatchedOps` converts match results into a flat operation vector.

## Control Flow
Clients build a `DynMatcher`, call `collectMatches` over a root IR operation, and then print or otherwise consume the returned `MatchResult` entries. Matchers that support bound matching populate a `SetVector<Operation *>`; the finder stores those operations in result order.

## Dependencies
The header depends on `MatchersInternal.h`, query session types, query definitions, and LLVM `SetVector`. Printing depends on `QuerySession` state such as output formatting and current IR context.

## Integration Points
The mlir-query command layer uses `MatchFinder` to implement match-style queries. Matcher implementations from `SliceMatchers.h` and registry-built `DynMatcher` objects plug into this finder without exposing their concrete types.

## Risks
Traversal order and duplicate handling affect user-visible output and should remain deterministic. Flattening can lose association between roots and bound operations. Printing relies on a valid `QuerySession`; stale or null operation pointers after IR mutation would be unsafe.

## Test/Build Signals
Tests should cover collection over nested IR, simple and bound matchers, deterministic ordering, duplicate suppression or preservation semantics, binding labels in printed output, and flattening behavior. Build signals include query tool compilation.
