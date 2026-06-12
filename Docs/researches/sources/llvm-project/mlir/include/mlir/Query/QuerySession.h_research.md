# Research: sources/llvm-project/mlir/include/mlir/Query/QuerySession.h

## Purpose
This header defines the per-interactive-session state for mlir-query. It gives query execution access to the root IR operation, source manager, source buffer id, matcher registry, named values, and termination flag.

## Important APIs/Data Structures
`QuerySession` stores `Operation *rootOp`, `llvm::SourceMgr &sourceMgr`, `unsigned bufferId`, and a const reference to `matcher::Registry`. Public accessors expose those objects. `namedValues` maps names to `matcher::VariantValue`, and `terminate` records when a quit query should end the loop.

## Control Flow
The driver constructs one session around the parsed input module and matcher registry. Query parsing and execution read registry data and source information through accessors. Query commands can store values in `namedValues` and can set `terminate` to stop the interactive session.

## Dependencies
It depends on MLIR `Operation`, mlir-query `Matcher/Registry.h`, LLVM `StringMap`, and `SourceMgr`.

## Integration Points
`Query` subclasses receive a `QuerySession` in `run`. The session is also consumed by parse completion and matcher construction to resolve named values and known matcher factories.

## Risks
The session does not own `rootOp`, `sourceMgr`, or the registry, so their lifetimes must dominate the session. `namedValues` stores `VariantValue` objects that may contain non-owning `StringRef` data. There is no explicit synchronization, so it is intended for single interactive command flow.

## Test/Build Signals
Tests should verify root operation access, buffer id/source manager propagation in diagnostics, registry lookup during parse/completion, named value storage, and `terminate` changes after a quit query.
