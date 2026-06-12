# Research: sources/llvm-project/mlir/lib/Dialect/Shape/IR/CMakeLists.txt

## Purpose
This CMake file defines generated canonicalization support and the main MLIR Shape dialect library.

## Important APIs/data structures
It sets `LLVM_TARGET_DEFINITIONS` to `ShapeCanonicalization.td`, runs `mlir_tablegen` to generate `ShapeCanonicalization.inc`, and creates public target `MLIRShapeCanonicalizationIncGen`. It then declares `MLIRShapeDialect`, compiling `Shape.cpp`, depending on `MLIRShapeOpsIncGen`, and linking required dialect/interface libraries.

## Control flow
CMake first configures canonicalization TableGen output, then declares the Shape dialect library. The dialect target compiles the implementation and links public dependencies needed by Shape operations and interfaces.

## Dependencies
Public link dependencies include arith, call interfaces, cast interfaces, control-flow interfaces, dialect base, func, function interfaces, infer type op interface, IR, side-effect interfaces, tensor dialect, and UB dialect.

## Integration points
This is the build target that packages Shape dialect IR behavior for downstream dialects, transforms, and tools. Generated canonicalization patterns and generated op declarations are prerequisites for compiling Shape.cpp.

## Risks
Generated include targets must stay synchronized with TableGen files and Shape.cpp includes. Adding operation traits or interfaces in Shape definitions may require updating the public link list here.

## Test/build signals
Successful generation of `ShapeCanonicalization.inc`, `MLIRShapeCanonicalizationIncGen`, and `MLIRShapeDialect` validates the build wiring. Shape dialect parser, verifier, canonicalization, and interface tests validate behavior downstream.
