# Research: sources/llvm-project/mlir/test/lib/Dialect/Transform/TestTransformDialectInterpreter.cpp

## Purpose
This file defines a test pass that erases Transform dialect schedule operations from a module.

## Important APIs/Data Structures
The pass is `TestTransformDialectEraseSchedulePass`, an `OperationPass<ModuleOp>`. It identifies operations implementing `transform::TransformOpInterface`.

## Control Flow
The pass walks the module in preorder. When it finds a transform op, it records the op and skips its nested contents. It then erases recorded operations in reverse order so nested ownership remains valid during deletion.

## Dependencies
It depends on Transform interfaces, builtin module ops, MLIR pass infrastructure, and LLVM reverse iteration.

## Integration Points
`registerTestTransformDialectEraseSchedulePass()` registers `test-transform-dialect-erase-schedule`.

## Risks
The pass removes all transform-interface operations regardless of dialect namespace. If non-schedule transform ops are embedded in payload IR, they are erased too.

## Test and Build Signals
Build validates transform interface availability. Lit tests run the pass and check that transform schedules disappear while non-transform payload IR remains.
