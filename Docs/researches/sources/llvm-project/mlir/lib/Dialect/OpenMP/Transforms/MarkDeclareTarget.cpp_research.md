# Research: sources/llvm-project/mlir/lib/Dialect/OpenMP/Transforms/MarkDeclareTarget.cpp

## Purpose

This file implements the `MarkDeclareTargetPass`. The pass marks functions and other declare-target-capable symbols as implicit OpenMP declare target when they are reachable from explicitly declare-target functions or from `omp.target` regions.

## Important APIs and data structures

- `MarkDeclareTargetPass` derives from the generated `omp::impl::MarkDeclareTargetPassBase`.
- `ParentInfo` carries the inherited `DeclareTargetDeviceType`, `DeclareTargetCaptureClause`, and `automap` setting.
- `processSymbolRef` resolves a `SymbolRefAttr`, checks `omp::DeclareTargetInterface`, updates declare-target metadata, and recurses into referenced symbols.
- `processReductionRefs` and `processReductionClauses` find `omp.declare_reduction` symbols referenced by reduction-bearing operations.
- `markNestedFuncs` walks an operation, follows `CallOpInterface` symbol callees, and follows reduction declaration regions.
- `llvm::SmallPtrSet<Operation *, 16>` prevents infinite recursion through call cycles and repeated reduction references.

## Control flow

`runOnOperation()` first scans top-level `FunctionOpInterface` operations in the module. For each function already marked declare target, it builds a `ParentInfo` from that function and recursively marks called functions and reduction helper bodies. It then walks every `omp::TargetOp`, using default target-region semantics of `device_type(nohost)`, `capture(to)`, and `automap=false`, and marks all nested call/reduction dependencies reachable from that target region.

When a reachable symbol is already declare target with a different device type, the pass upgrades it to `any`. Otherwise it writes the inherited declare-target metadata. Reduction declarations are not themselves marked through `DeclareTargetInterface`; their bodies are traversed so helper functions called inside reductions are marked.

## Dependencies

The pass depends on OpenMP dialect interfaces and ops, MLIR operation and symbol table APIs, `CallOpInterface`, generated OpenMP pass declarations, and LLVM utilities including `SmallPtrSet` and `TypeSwitch`.

## Integration points

This pass feeds OpenMP offload lowering by ensuring transitive device-call dependencies are marked before translation or outlining. It integrates with any operation implementing `DeclareTargetInterface`, not only one concrete function type, and with OpenMP reduction clauses on loop, parallel, sections, simd, target, task, teams, and wsloop operations.

## Risks

- The `visited` set is passed by value, so recursion receives a copy. That preserves branch-local state but can revisit the same operation through separate paths more often than necessary.
- Only symbol-ref callees through `CallOpInterface` are followed; indirect calls or non-symbol call mechanisms are outside this pass.
- Reverse offloading is explicitly left as a TODO, so target-region device type defaults to `nohost`.
- Newly added OpenMP operations with reduction-like symbol attributes must be added to `processReductionClauses` or their helper functions may not be marked.
- If a symbol lookup fails, the pass silently skips it, leaving diagnostics to other verification stages.

## Test/build signals

Tests should check that functions called from explicit declare-target functions and `omp.target` regions receive declare-target metadata, that conflicting device types are upgraded to `any`, that reduction helper functions are traversed, and that recursive call graphs terminate. Build coverage comes from the `MLIROpenMPTransforms` target and generated pass declarations.
