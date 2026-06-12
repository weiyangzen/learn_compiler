# Research: sources/llvm-project/mlir/lib/Dialect/Index/CMakeLists.txt

## Purpose
Adds the Index dialect IR subdirectory to the build.

## Important APIs/data structures
The file contains only `add_subdirectory(IR)`.

## Control Flow
CMake delegates all Index dialect library definitions to `lib/Dialect/Index/IR/CMakeLists.txt`.

## Dependencies
No direct library dependencies are declared here; they are handled by the IR subdirectory.

## Integration Points
This is the parent build hook that makes the Index dialect available when the Dialect tree is included.

## Risks
Moving or renaming the IR directory requires updating this entry. New sibling Index components would need additional subdirectory declarations here.

## Test/build signals
Successful CMake configuration should descend into the IR directory and create the `MLIRIndexDialect` target.
