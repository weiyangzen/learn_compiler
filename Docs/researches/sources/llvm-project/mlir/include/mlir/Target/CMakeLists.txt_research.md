# Research: sources/llvm-project/mlir/include/mlir/Target/CMakeLists.txt

## Purpose
Defines the include-tree CMake traversal for MLIR target headers by adding the LLVMIR subdirectory. It is intentionally minimal and delegates generated interface/pass headers to nested CMake files.

## Important APIs/Data Structures
The only API-like directive is `add_subdirectory(LLVMIR)`, which makes the LLVMIR include CMake rules visible to the build. There are no C++ data structures.

## Control Flow
CMake configuration enters this file, then descends into `Target/LLVMIR` where TableGen interface headers and transform pass headers are generated.

## Dependencies
Depends on CMake and the surrounding LLVM/MLIR build macros being available from the parent build.

## Integration Points
Integrated with the MLIR include build so generated headers under `mlir/Target/LLVMIR` are available before libraries compile.

## Risks
The risk is omission: adding target include subtrees here incorrectly can prevent generated headers from being produced. Its current minimal scope means non-LLVMIR target headers depend on library-level CMake elsewhere.

## Test/Build Signals
Build signal is successful CMake configuration and generation of LLVMIR include TableGen targets.
