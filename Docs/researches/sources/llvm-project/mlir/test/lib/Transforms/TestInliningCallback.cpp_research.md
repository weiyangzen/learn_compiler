# Research: sources/llvm-project/mlir/test/lib/Transforms/TestInliningCallback.cpp

## Purpose
Tests inliner callbacks, especially custom clone behavior and multi-block handling.

## Important APIs/Data Structures
Defines `InlinerCallback`, `testDoClone`, `InlinerConfig::setCloneCallback`, `setCanHandleMultipleBlocks`, `CallGraph`, and `scf::ExecuteRegionOp` wrapping.
Local definitions observed: `InlinerCallback`.

## Control Flow
The clone callback creates an `scf.execute_region`, clones the source region into it, rewrites `test.return` to `scf.yield`, and emits a `test.return` after the execute_region. The pass then resolves and inlines functional-region callees similarly to the simpler inliner test.

## Dependencies
Depends on TestDialect/TestOps, Func and SCF dialects, call graph analysis, inliner utilities, and IR mapping.
Includes/imports observed: `TestDialect.h`; `TestOps.h`; `mlir/Analysis/CallGraph.h`; `mlir/Dialect/Func/IR/FuncOps.h`; `mlir/Dialect/SCF/IR/SCF.h`; `mlir/IR/BuiltinOps.h`; `mlir/IR/IRMapping.h`; `mlir/Pass/Pass.h`; ....

## Integration Points
Registered as `test-inline-callback`; declares SCF as a dependent dialect so the callback can materialize `scf.execute_region`.

## Risks
The callback assumes the inline block ends with the call and that cloned returns are `test.return`; unusual regions can fail or be skipped.

## Test/Build Signals
Tests should check both callback-produced SCF wrapping and normal call/callee erasure.

Source length: 150 lines.
