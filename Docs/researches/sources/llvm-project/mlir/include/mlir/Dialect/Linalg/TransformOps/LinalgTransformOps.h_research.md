# Research: sources/llvm-project/mlir/include/mlir/Dialect/Linalg/TransformOps/LinalgTransformOps.h

## Purpose
This header exposes generated C++ declarations for Linalg-specific Transform dialect operations and declares shared helper APIs used by those operations.

## Important APIs/Data Structures
The header forward-declares Linalg, SCF, tensor, and transform types needed by generated builders and implementations. It defines marker structs `TileSizesSpec` and `NumThreadsSpec` for builder overload disambiguation. The key hand-written helper is `tileToForallOpImpl`, which implements tiling to `scf.forall` using mixed thread/tile sizes, optional device mapping, and returns an `scf::SCFTilingResult`.

The header includes generated enum declarations from `LinalgTransformOpsEnums.h.inc` and generated op classes from `LinalgTransformOps.h.inc`.

## Control Flow
Clients include this header to use generated transform op classes. Implementations call `tileToForallOpImpl` from specific transform op `apply` methods when converting a target operation to `scf.forall` tiling.

## Dependencies
It depends on bufferization, func, Linalg IR, Transform dialect attributes/types/interfaces, structured ops utilities, operation assembly, and region kind interfaces. It also depends on generated TableGen outputs from `LinalgTransformOps.td` and `LinalgTransformEnums.td`.

## Integration Points
This is the C++ API layer for the Linalg transform dialect extension. It connects TableGen declarations to implementations, transform interpreter state, SCF tiling utilities, tensor pack/pad/unpack transforms, and Linalg IR operations.

## Risks
Because it includes broad dialect headers, dependency cycles and compile-time growth are risks. The `tileToForallOpImpl` signature is a shared contract between multiple ops and implementation files; changes can ripple across tiling transforms. Generated include names must match CMake outputs exactly.

## Test/Build Signals
Compilation of the transform dialect extension verifies generated op classes and helper declarations. Functional signals include transform dialect tests for `structured.tile_using_forall`, GPU mapping transforms, and all ops whose builders depend on this header.
