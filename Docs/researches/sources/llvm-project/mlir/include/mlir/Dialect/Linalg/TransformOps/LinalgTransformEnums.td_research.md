# Research: sources/llvm-project/mlir/include/mlir/Dialect/Linalg/TransformOps/LinalgTransformEnums.td

## Purpose
This TableGen file defines enum attributes used by Linalg transform and match operations.

## Important APIs/Data Structures
`MatchInterfaceEnum` encodes interfaces that `structured.match` can target: `LinalgOp`, `TilingInterface`, and `LoopLikeInterface`. `TransposeMatmulInput` encodes which matmul input to transpose when applying `structured.transpose_matmul`: `lhs` or `rhs`. Both enums live in C++ namespace `mlir::transform`.

## Control Flow
TableGen emits enum attribute declarations and definitions. Transform ops reference the generated enum types in their attributes, parser/printer code, builders, and verifiers.

## Dependencies
The file includes `mlir/IR/EnumAttr.td`. CMake generates `LinalgTransformOpsEnums.h.inc` and `.cpp.inc` from this file.

## Integration Points
`MatchInterfaceEnum` is used by `structured.match`. `TransposeMatmulInput` is used by `structured.transpose_matmul`. The generated header is included by `LinalgTransformOps.h` before generated op classes.

## Risks
Enum case names and integer values are serialized in IR and C++ APIs. Renaming or reordering values can break textual IR, bytecode-like assumptions, and downstream source. New enum cases require updates in verifiers and transform implementations.

## Test/Build Signals
Build should generate enum declaration/definition includes. Parser/printer tests should cover enum spellings in transform IR, and transform behavior tests should cover both matmul transpose choices and all match interface cases.
