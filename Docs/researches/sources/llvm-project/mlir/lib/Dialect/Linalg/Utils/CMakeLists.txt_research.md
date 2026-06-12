# Research: sources/llvm-project/mlir/lib/Dialect/Linalg/Utils/CMakeLists.txt

## Purpose

This CMake file defines the `MLIRLinalgUtils` dialect library target. The target compiles `Utils.cpp` and exposes utility functionality used by MLIR Linalg dialect transformations and related infrastructure.

## Important APIs/data structures

The primary CMake API is `add_mlir_dialect_library(MLIRLinalgUtils ...)`. It declares the library source list, additional header directory, and public link dependencies.

The only compiled source listed here is `Utils.cpp`. The target name `MLIRLinalgUtils` is the build-system integration handle that other MLIR libraries can depend on.

`ADDITIONAL_HEADER_DIRS` points at `${MLIR_MAIN_INCLUDE_DIR}/mlir/Dialect/Linalg`, making Linalg headers part of this target's public header context.

## Control Flow

CMake processes this file by creating the `MLIRLinalgUtils` target, adding `Utils.cpp` as its implementation source, registering the Linalg include directory as an additional header directory, and attaching public link dependencies.

There is no conditional logic, generated source rule, tablegen rule, or platform-specific branch in this file.

## Dependencies

The target publicly links against `MLIRAffineDialect`, `MLIRAffineAnalysis`, `MLIRAffineUtils`, `MLIRArithDialect`, `MLIRFuncDialect`, `MLIRIR`, `MLIRLinalgDialect`, `MLIRSCFDialect`, `MLIRPass`, `MLIRTensorUtils`, and `MLIRTransformUtils`.

Because the dependencies are public, downstream targets that link `MLIRLinalgUtils` also inherit these usage requirements. This is appropriate for a utility library whose headers and inline helpers may expose types from these MLIR dialect and transform libraries.

## Integration Points

`MLIRLinalgUtils` is an internal MLIR library target that other Linalg transform, dialect, or pass libraries can link when they need shared utility code from `mlir/lib/Dialect/Linalg/Utils/Utils.cpp`.

The public dependencies indicate that the utility implementation integrates with Affine analysis/utilities, Arith, Func, core IR, Linalg dialect definitions, SCF, Pass infrastructure, Tensor utilities, and Transform utilities.

## Risks

Since all link dependencies are public, unnecessary dependencies here can increase downstream coupling and rebuild scope. Removing a dependency without checking `Utils.cpp` and public headers can break consumers that rely on transitive linkage.

The file only lists `Utils.cpp`; adding new utility implementation files requires updating this CMake target or they will not be built.

Because there is no conditional logic, platform-specific dependency issues must be handled in linked targets or parent CMake configuration rather than here.

## Test/build signals

The main build signal is successful construction of the `MLIRLinalgUtils` target and downstream libraries that link it. Link failures would usually indicate a missing or stale dependency in `LINK_LIBS PUBLIC`.

Relevant test signals are MLIR Linalg utility users compiling and linking, plus any Linalg transform tests that exercise utilities implemented in `Utils.cpp`.
