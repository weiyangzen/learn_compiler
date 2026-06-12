# Research: sources/llvm-project/mlir/lib/ExecutionEngine/SparseTensor/CMakeLists.txt

## Purpose
This CMake file defines the sparse tensor runtime support library used by MLIR execution-engine code. It intentionally builds a standalone static-style MLIR library rather than a shared `mlir_*_utils` library because the runtime exposes C++ types such as `std::vector` that are unsafe across Windows DLL boundaries.

## Important APIs/data structures
The target is `MLIRSparseTensorRuntime`. Its compiled sources are `File.cpp`, `MapRef.cpp`, and `Storage.cpp`. It is marked `EXCLUDE_FROM_LIBMLIR` and `STANDALONE`, links publicly to `MLIRSparseTensorEnums` and `mlir_float16_utils`, and sets `CXX_STANDARD` to 17.

## Control Flow
CMake creates the library, attaches dependencies, sets the language standard, checks compiler support for `-Wweak-vtables`, and conditionally applies that warning flag to the target.

## Dependencies
The build depends on MLIR's CMake helper `add_mlir_library`, sparse tensor enum definitions, and float16 utilities. The optional warning check depends on `check_cxx_compiler_flag` infrastructure being available in the surrounding build.

## Integration Points
`SparseTensorRuntime.cpp` and execution-engine binaries link this runtime target to get file parsing, map-reference helpers, and storage-base definitions. The target naming deliberately avoids the shared-library naming scheme used by `mlir_c_runner_utils` and similar utility libraries.

## Risks
Adding sources that expose more C++ standard-library ABI across DLL boundaries would reinforce the reason this must not become a shared runtime. Omitting new sparse tensor implementation files from this list would cause link failures only when the missing symbols are used. The target assumes C++17 support.

## Test/build signals
The primary signal is successful configuration and compilation of `MLIRSparseTensorRuntime`. Additional build confidence comes from Windows builds not attempting to export `std::vector`-based APIs from a DLL, and sparse tensor execution tests linking the target without unresolved symbols.
