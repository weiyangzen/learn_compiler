# Research: sources/llvm-project/mlir/include/mlir/Query/Query.h

## Purpose
This header declares the command abstraction for mlir-query. It models parsed query lines as executable query objects that can inspect or mutate a `QuerySession` and write results to an output stream.

## Important APIs/Data Structures
`QueryKind` enumerates invalid, no-op, help, match, and quit commands. `Query` is an intrusive ref-counted polymorphic base with `run`. `QueryRef` is an `llvm::IntrusiveRefCntPtr<Query>`. `parse` converts a line into a query object, while `complete` returns line-editor completions. Concrete query types are `InvalidQuery`, `NoOpQuery`, `HelpQuery`, `QuitQuery`, and `MatchQuery`.

## Control Flow
A tool reads a command line, calls `parse`, then invokes `run(os, session)` on the resulting query. Invalid queries report parse errors, no-op and help have simple output behavior, quit marks session termination, and match queries run a `matcher::DynMatcher` against the session root operation.

## Dependencies
It depends on `Matcher/VariantValue.h`, LLVM intrusive ref counting, `StringRef`, `LineEditor`, raw streams, and `llvm::LogicalResult`.

## Integration Points
`MatchQuery` connects parsed matcher expressions to matcher execution. `parse` and `complete` consume the session registry, named values, and source information held by `QuerySession`.

## Risks
`MatchQuery::source` is a `StringRef`, so the backing command text must outlive uses. `run` failures must be propagated to the interactive driver. Adding query kinds requires keeping `QueryKind`, parser dispatch, completion, and `classof` methods consistent.

## Test/Build Signals
Tests should exercise parsing and running all query kinds, completion candidates from registered matchers, invalid syntax diagnostics, quit session termination, and match execution over a small MLIR module.
