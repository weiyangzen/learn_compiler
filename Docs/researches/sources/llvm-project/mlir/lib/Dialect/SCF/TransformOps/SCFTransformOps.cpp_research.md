# Research: sources/llvm-project/mlir/lib/Dialect/SCF/TransformOps/SCFTransformOps.cpp

## Purpose

`SCFTransformOps.cpp` implements transform dialect operations that apply SCF loop and control-flow transformations to payload IR. It bridges transform handles to concrete SCF/Affine transformations such as forall conversion, parallel-to-for lowering, outlining, peeling, pipelining, promotion, unrolling, coalescing, branch selection, and sibling loop fusion.

## Important APIs/data structures

- Pattern population ops:
  - `ApplyForLoopCanonicalizationPatternsOp`
  - `ApplySCFStructuralConversionPatternsOp`
  - `ApplySCFToControlFlowPatternsOp`
- Conversion transform ops:
  - `ForallToForOp`
  - `ForallToParallelOp`
  - `ParallelForToNestedForOps`
- Loop transform ops:
  - `LoopOutlineOp`
  - `LoopPeelOp`
  - `LoopPipelineOp`
  - `LoopPromoteIfOneIterationOp`
  - `LoopUnrollOp`
  - `LoopUnrollAndJamOp`
  - `LoopCoalesceOp`
  - `LoopCoalesceNestedOp`
  - `LoopFuseSiblingOp`
- Control-flow transform op:
  - `TakeAssumedBranchOp`
- Helper functions include `wrapInExecuteRegion()`, `loopScheduling()`, `replaceOpWithRegion()`, `isOpSibling()`, `isForallWithIdenticalConfiguration()`, and `isForWithIdenticalConfiguration()`.
- `SCFTransformDialectExtension` registers generated transform ops and declares generated Affine and Func dialects.

## Control Flow

Pattern-population ops simply add existing SCF or conversion patterns to a provided pattern set or conversion target. These are declarative transform entry points around existing rewrite infrastructure.

The forall/parallel conversion ops fetch payload ops from transform state, require exactly one payload op, type-check it, reject unsupported shared outputs where needed, invoke SCF transformation helpers, and populate transform results with the newly created loops.

`LoopOutlineOp` wraps a single-region payload op in `scf.execute_region`, calls outlining on that region, inserts the outlined function into the nearest symbol table, rewrites the call callee symbol, and returns both function and call handles.

`LoopPeelOp`, `LoopPipelineOp`, promotion, unroll, unroll-and-jam, coalesce, and nested-coalesce all implement `applyToOne`-style transforms over loop-like payloads. They delegate to existing SCF or Affine utility functions, convert failures into silenceable transform diagnostics, and return transformed handles where the operation schema expects them.

`TakeAssumedBranchOp` replaces an `scf.if` with the contents of the selected single-block region. It inlines the region before the if, replaces if results with the terminator operands, and erases the terminator.

`LoopFuseSiblingOp` validates that target and source handles each point to one operation, checks same-block sibling and dominance constraints, then fuses either matching `scf.for` loops or matching `scf.forall` loops with identical bounds/steps/mapping. The result handle is set to the fused loop.

Finally, `SCFTransformDialectExtension` registers the generated transform op classes and `registerTransformDialectExtension()` adds the extension to a dialect registry.

## Dependencies

- SCF transform helpers from `mlir/Dialect/SCF/Transforms/Patterns.h`, `Transforms.h`, and `Utils.h`.
- SCF-to-ControlFlow conversion patterns.
- Affine loop utilities for affine loop unroll, unroll-and-jam, and coalescing.
- Func dialect operations for outlined functions and calls.
- Transform dialect interfaces, transform rewriter/results/state, and transform memory effects.
- Vector dialect support for transfer-read latency in loop pipelining scheduling.
- Dominance analysis for sibling fusion legality checks.

## Integration Points

- Transform scripts can reference these ops after registering the SCF transform dialect extension.
- The file maps transform handles to payload ops through `TransformState`, and returns new handles through `TransformResults`.
- SCF transformation utilities provide the actual IR rewrites; this file mostly validates payload shape and translates errors into transform dialect diagnostics.
- Outlining integrates with symbol tables and `func::FuncOp`/`func::CallOp`.
- Pattern-population ops integrate with transform dialect's apply-patterns flow.

## Risks

- Several ops require exactly one payload op; passing multi-op handles produces silenceable or definite failures.
- Forall-to-for and forall-to-parallel reject shared outputs because those conversions expect bufferized or output-free forall loops.
- `LoopPipelineOp` uses a simple latency schedule that treats vector transfer reads specially and otherwise assumes latency one; it is not a full dependence scheduler.
- `LoopCoalesceNestedOp` scans for the first nested `scf.for` in each body, including imperfect nests, so transform users should understand that it may not match only perfectly nested loops.
- Sibling fusion checks dominance and identical loop configuration but explicitly do not prove side-effect independence.
- `TakeAssumedBranchOp` requires the selected branch region to be single-block.

## Test/build signals

- Build depends on generated `SCFTransformOps.cpp.inc` and the library dependencies declared in the adjacent CMake file.
- Transform dialect tests should exercise success and failure diagnostics for wrong handle cardinality, wrong payload type, unsupported forall outputs, and incompatible fusion targets.
- Pipelining tests should inspect generated loop structure under different iteration interval and read latency settings.
- Outlining tests should verify inserted symbols and call target attributes.
- Fusion tests should cover same-block dominance failures and matching/non-matching bounds for `scf.for` and `scf.forall`.
