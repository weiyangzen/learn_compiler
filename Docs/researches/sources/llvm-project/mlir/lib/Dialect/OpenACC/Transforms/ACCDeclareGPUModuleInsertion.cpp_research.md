# Research: sources/llvm-project/mlir/lib/Dialect/OpenACC/Transforms/ACCDeclareGPUModuleInsertion.cpp

## Purpose
Copies top-level globals carrying the `acc.declare` attribute into the OpenACC GPU module so device code can reference the same symbols as host code. It avoids creating a GPU module when there are no eligible globals.

## Important APIs/data structures
The pass is `ACCDeclareGPUModuleInsertion`, generated from `ACCDeclareGPUModuleInsertionBase`. It uses `ModuleOp`, `gpu::GPUModuleOp`, `SymbolOpInterface`, `SymbolTable`, `OperationEquivalence`, `acc::getDeclareAttrName()`, and `acc::OpenACCSupport::getOrCreateGPUModule`.

## Control Flow
`runOnOperation` first scans the module body with `hasAccDeclareGlobals`. If a candidate exists, it obtains or creates the GPU module through `OpenACCSupport`. `copyGlobalsToGPUModule` then walks top-level module operations, filters by `acc.declare`, requires symbol-bearing ops, checks for same-name GPU symbols, reuses structurally equivalent definitions, and clones missing globals into the GPU symbol table.

## Dependencies
Depends on the GPU dialect, OpenACC dialect and analysis support, MLIR symbol interfaces, builtin module ops, and operation equivalence helpers.

## Integration Points
Runs after passes that add `acc.declare`, notably explicit declare lowering or `ACCImplicitDeclare`. It feeds device lowering by ensuring GPU module symbol lookup can resolve declared globals.

## Risks
Duplicate symbols are accepted only if structurally equivalent; location-insensitive equivalence still rejects semantically compatible but textually different globals. Non-symbol operations with `acc.declare` are silently skipped. Failure to create a GPU module emits NYI but does not explicitly signal pass failure in this implementation.

## Test/build signals
Build coverage comes through `MLIROpenACCTransforms`. Useful tests should cover no-candidate modules, GPU module creation, existing equivalent globals, conflicting duplicate symbols, and cloning of multiple declared globals.
