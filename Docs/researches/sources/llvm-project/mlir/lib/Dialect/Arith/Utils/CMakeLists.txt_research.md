# Research: sources/llvm-project/mlir/lib/Dialect/Arith/Utils/CMakeLists.txt

## Purpose
This CMake file defines the `MLIRArithUtils` support library that packages reusable Arith utility functions.

## Important APIs/data structures
The build API is `add_mlir_dialect_library`. It compiles `Utils.cpp`, exposes `${MLIR_MAIN_INCLUDE_DIR}/mlir/Dialect/Arith/Utils`, and links against Arith, AsmParser, Complex, Dialect, DialectUtils, and IR libraries.

## Control Flow
CMake creates a standalone dialect utility library rather than folding these helpers into the transform library. This lets analysis, transform, and dialect code link only the utility layer when needed.

## Dependencies
The dependencies mirror the implementation needs in `Utils.cpp`: Arith op builders, parser support for float type parsing, Complex construction, static value utilities, and core MLIR IR support.

## Integration Points
Targets that call `inferExpandShapeOutputShape`, scalar conversion helpers, `ArithBuilder`, `createProduct`, or `parseFloatType` should link `MLIRArithUtils`.

## Risks
If a helper gains a dependency on another dialect or interface, this file must be updated. Missing public links can produce downstream link errors because this library exports utility symbols.

## Test/build signals
The build signal is successful creation and linking of `MLIRArithUtils`. Unit or pass tests that use Arith utilities indirectly validate this target.
