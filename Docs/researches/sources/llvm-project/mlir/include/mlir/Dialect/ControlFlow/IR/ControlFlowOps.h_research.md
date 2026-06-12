# Research: sources/llvm-project/mlir/include/mlir/Dialect/ControlFlow/IR/ControlFlowOps.h

## Purpose
Provides the public C++ op declarations for the ControlFlow dialect.

## Important APIs/Data Structures
The file includes generated op classes via `ControlFlowOps.h.inc` and forward-declares `PatternRewriter`; generated classes cover `cf.assert`, `cf.br`, `cf.cond_br`, and `cf.switch` from the TableGen spec.

## Control Flow
No local algorithm is implemented. Include order brings in the dialect declaration and operation/interface dependencies before generated op declarations.

## Dependencies
Depends on bytecode, builders, builtin types, op implementation, control-flow and side-effect interfaces, and `ControlFlow.h`.

## Integration Points
Used by passes, parsers/printers, canonicalizers, conversions, and pattern rewrites that create or inspect `cf` ops.

## Risks
Generated declarations depend on matching traits and custom methods implemented elsewhere. Interface drift can break branch analyses and rewrites.

## Test/Build Signals
Build signals include compilation of users and generated op headers. Tests for branch canonicalization, switch verification, and control-flow conversions exercise this surface.
