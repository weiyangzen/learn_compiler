# Research: sources/llvm-project/mlir/test/lib/IR/TestSideEffects.cpp

## Purpose
This file tests memory side-effect and custom parametric effect interfaces by walking operations and emitting remarks describing their effects.

## Important APIs/Data Structures
- `SideEffectsPass` is an `OperationPass<ModuleOp>` registered as `test-side-effects`.
- It uses `MemoryEffectOpInterface`, `MemoryEffects::EffectInstance`, `TestEffectOpInterface`, and `TestEffects::EffectInstance`.
- It reports standard allocate/free/read/write effects, effect values, symbol references, resources, and custom effect parameters.

## Control Flow
The pass first walks memory-effect operations, skips terminators, gathers effects, and emits remarks for no-effect or each effect instance. It then walks operations implementing the test effect interface and emits remarks for parametric effects.

## Dependencies
The file depends on generated/local `TestOps.h` and pass infrastructure.

## Integration Points
`registerSideEffectTestPasses()` exposes the pass to tests for generated side-effect interface implementations and resource reporting.

## Risks
The pass assumes effect instances use known standard effect kinds for the first diagnostic branch. Terminators are skipped for memory-effect reporting but not for custom test effects.

## Test/Build Signals
Expected signals are operation remarks describing effect kind, operand/result/block/symbol attachment, resource name, or custom parameters.
