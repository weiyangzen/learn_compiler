# Research: sources/llvm-project/mlir/examples/toy/Ch4/include/toy/Passes.h

## Purpose
Declares the public factory for Ch4 Toy compiler passes. In this listed subset, it exposes the shape inference pass to the driver or pass pipeline without including implementation details.

## Important APIs/Data Structures
- Forward declares `mlir::Pass`.
- Declares `mlir::toy::createShapeInferencePass()` returning `std::unique_ptr<Pass>`.

## Control Flow
The header has no runtime control flow. Callers include it, invoke the factory, and add the returned pass to an MLIR pass manager.

## Dependencies
Includes `<memory>` and relies on a forward declaration of MLIR's `Pass` class. The implementation is compiled from Ch4 `mlir/ShapeInferencePass.cpp`, which is outside this work item's listed files but referenced by the build.

## Integration Points
Used by Ch4 driver/pipeline code to schedule Toy shape inference. It complements `ShapeInferenceInterface.h` and operation interface declarations in `Ops.td`.

## Risks
Factory declaration and implementation must stay in sync. Because the return type is an owning pointer to the base `Pass`, callers cannot inspect pass internals and must rely on pipeline behavior and diagnostics.

## Test/Build Signals
Build signal is successful linking of any file that calls `createShapeInferencePass()` against `ShapeInferencePass.cpp`. Runtime signal is a Ch4 pass pipeline that updates unranked Toy operation results to inferred ranked shapes.
