# Research: sources/llvm-project/mlir/lib/Query/Query.cpp

## Purpose
Implements top-level mlir-query commands: parsing/completion entry points plus execution for invalid, no-op, help, quit, and match queries.

## Important APIs/data structures
Exports `parse` and `complete` wrappers around `QueryParser`. Query classes implement `run`. `extractFunction` builds a `func::FuncOp` from matched operations when a matcher carries a function name.

## Control Flow
`MatchQuery::run` obtains the root op from `QuerySession`, collects matches with `MatchFinder`, and either prints each match or extracts flattened matches into a temporary function. Function extraction collects operands/results, clones operations through `IRMapping`, returns cloned results, removes unused arguments, verifies, prints, and erases the temporary function.

## Dependencies
Depends on `QueryParser`, `func` dialect operations, `IRMapping`, verifier, `MatchFinder`, `QuerySession`, and LLVM streams/source manager.

## Integration Points
This is the user-command execution layer for mlir-query and connects parsed matcher expressions to the MLIR IR being inspected.

## Risks
Extraction does not handle operations with nested compute regions, per the TODO. Function arguments are collected naively from all operands, so duplicate operands can create duplicate arguments that later need cleanup.

## Test/build signals
mlir-query command tests should verify match output, extraction output, invalid query reporting, help text, and quit state mutation.
