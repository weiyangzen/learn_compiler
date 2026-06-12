# Research: sources/llvm-project/mlir/lib/Dialect/SCF/CMakeLists.txt

## Purpose
This top-level CMake file registers the SCF dialect subdirectories for IR, transform ops, transforms, and utilities.

## Important APIs/data structures
It uses `add_subdirectory(IR)`, `add_subdirectory(TransformOps)`, `add_subdirectory(Transforms)`, and `add_subdirectory(Utils)`. There are no runtime APIs or data structures.

## Control Flow
CMake configuration descends into the SCF subdirectories in the listed order, making the IR target available before transform-related components.

## Dependencies
The file depends on the corresponding subdirectory CMake files and parent MLIR CMake infrastructure.

## Integration Points
This is the entry point that includes SCF IR, transform dialect extensions, transformation passes, and utilities in the build.

## Risks
Omitting or renaming a subdirectory here removes that SCF component from the build. New top-level SCF components require explicit additions.

## Test/build signals
Successful CMake configuration should expose SCF IR, TransformOps, Transforms, and Utils targets. Missing target errors in tools or libraries indicate this top-level wiring may be incomplete.
