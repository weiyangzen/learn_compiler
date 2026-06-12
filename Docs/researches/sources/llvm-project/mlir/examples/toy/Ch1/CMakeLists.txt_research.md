# Research: sources/llvm-project/mlir/examples/toy/Ch1/CMakeLists.txt

## Purpose
Builds the chapter 1 Toy compiler tutorial executable.

## Important APIs/Data Structures
Uses `add_toy_chapter(toyc-ch1 ...)` with source `toyc.cpp` and LLVM link components `Core` and `Support`.

## Control Flow
The file declares required LLVM components and delegates executable creation to the parent Toy macro.

## Dependencies
Depends on the parent `add_toy_chapter` macro and chapter 1 sources/headers.

## Integration Points
Integrated as the first Toy tutorial chapter, focused on lexing/parsing/AST dumping before MLIR lowering.

## Risks
Only the CMake entry is shown here; missing `toyc.cpp` or header include paths would fail in the child build.

## Test/Build Signals
Signals are a built `toyc-ch1` target and dependency from aggregate `Toy`.
