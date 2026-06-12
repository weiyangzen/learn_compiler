# Research: sources/llvm-project/mlir/examples/toy/Ch4/include/toy/ShapeInferenceInterface.td

## Purpose
Defines the Ch4 Toy shape inference operation interface in TableGen. This interface gives passes a uniform method to ask operations to infer and set their result shapes.

## Important APIs/Data Structures
- Defines `ShapeInferenceOpInterface : OpInterface<"ShapeInference">`.
- Declares one interface method: `void inferShapes()` with description `Infer and set the output shape for the current operation.`
- Includes `mlir/IR/OpBase.td` for ODS interface definitions.

## Control Flow
At build time, `mlir_tablegen` emits C++ declarations and definitions for the interface. At runtime, operations that declare `DeclareOpInterfaceMethods<ShapeInferenceOpInterface>` provide concrete `inferShapes()` implementations, and passes invoke the method through the interface.

## Dependencies
Depends on MLIR ODS interface infrastructure. Ch4 `Ops.td` includes this file before declaring shape-inference-capable operations.

## Integration Points
Feeds `include/toy/CMakeLists.txt` targets `ShapeInferenceOpInterfaces.h.inc` and `.cpp.inc`, is wrapped by `ShapeInferenceInterface.h`, and is consumed by Ch4 operation definitions and the shape inference pass.

## Risks
Changing the method signature requires updating every operation implementation and pass caller. The interface does not encode preconditions or failure reporting, so implementations must either be total or handle uninferable shapes conservatively.

## Test/Build Signals
Build signal is successful `ToyCh4ShapeInferenceInterfaceIncGen` generation. Runtime signal is Ch4 shape inference passes invoking `inferShapes()` on operations such as add, multiply, transpose, and cast.
