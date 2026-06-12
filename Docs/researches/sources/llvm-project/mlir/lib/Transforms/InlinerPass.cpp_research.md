# Research: sources/llvm-project/mlir/lib/Transforms/InlinerPass.cpp

## Purpose
This file implements the inliner pass wrapper around MLIR's inliner driver. It configures bottom-up call graph inlining, profitability, and optional pre/post-inline optimization pipelines.

## Important APIs/data structures
`InlinerPass` derives from generated `impl::InlinerPassBase`. It owns an `InlinerConfig`, supports default and op-specific `OpPassManager` pipelines, and exposes `runPipelineHelper` so the foreign inliner driver can invoke protected pass pipeline execution. Factories create inliner passes with op pipelines and optional default pipeline builders.

## Control Flow
Constructors initialize the default canonicalizer optimization pipeline and optional op-specific pipelines. `initializeOptions` parses textual default and op-specific pipelines into `InlinerConfig` and updates max iterations. `runOnOperation` obtains `CallGraph`, verifies the root operation is a symbol table, builds a profitability callback from `inliningThreshold`, constructs `Inliner`, and calls `doInlining`. Profitability compares callee operation count to caller operation count, with threshold `0` disabling and unsigned `-1` allowing all.

## Dependencies
It depends on call graph analysis, pass manager support, inliner utilities, generated pass declarations, canonicalizer pass creation, and debug logging.

## Integration Points
The inliner driver uses dialect-specific inlining interfaces through `mlir/Transforms/Inliner.h`. Op-specific pipelines let users optimize callable operations under different anchors. The pass is registered through generated pass infrastructure.

## Risks
The pass must run on a symbol table operation or it fails. The operation-count profitability heuristic is simple and may not model cost accurately. Parsing the default pipeline string in a lambda discards parse failure with `(void)`, so invalid default pipeline strings may fail later or silently produce empty behavior depending on parser effects.

## Test/build signals
Tests should cover symbol-table enforcement, threshold behavior, recursive/SCC inlining, default canonicalizer pipeline use, op-specific pipeline parsing, max iteration limits, and inliner failure propagation.
