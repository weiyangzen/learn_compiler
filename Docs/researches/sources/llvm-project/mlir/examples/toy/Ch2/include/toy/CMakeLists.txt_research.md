# Research: sources/llvm-project/mlir/examples/toy/Ch2/include/toy/CMakeLists.txt

## Purpose
Defines TableGen generation for the Ch2 Toy dialect operations and dialect declarations.

## Important APIs/Data Structures
- Sets `LLVM_TARGET_DEFINITIONS Ops.td`.
- Runs `mlir_tablegen` for `Ops.h.inc`, `Ops.cpp.inc`, `Dialect.h.inc`, and `Dialect.cpp.inc`.
- Declares public TableGen target `ToyCh2OpsIncGen`.

## Control Flow
CMake points TableGen at `Ops.td`, emits operation declarations/definitions and dialect declarations/definitions, then exposes a generated-header target for parent build dependencies.

## Dependencies
Depends on MLIR TableGen support and the chapter's `Ops.td`. Consumers depend on generated files through `toy/Dialect.h` and `mlir/Dialect.cpp`.

## Integration Points
The parent chapter target lists `ToyCh2OpsIncGen` in `DEPENDS`, ensuring generated headers exist before compiling Toy dialect users.

## Risks
Any change to operation names, traits, interfaces, builders, parsers, or verifiers in `Ops.td` affects the generated C++ API. Missing this target from parent dependencies risks build races.

## Test/Build Signals
Build signal is creation of `ToyCh2OpsIncGen` and generated `.inc` files under the CMake binary include tree. Downstream compile success of `Dialect.cpp` confirms the generated API matches handwritten methods.
