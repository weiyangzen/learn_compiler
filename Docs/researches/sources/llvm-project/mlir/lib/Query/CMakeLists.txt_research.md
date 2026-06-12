# Research: sources/llvm-project/mlir/lib/Query/CMakeLists.txt

## Purpose
This CMake file defines the `MLIRQuery` library and connects the query subsystem to its matcher subdirectory.

## Important APIs/data structures
The build API is `add_mlir_library(MLIRQuery ...)`. It compiles `Query.cpp` and `QueryParser.cpp`, exposes `${MLIR_MAIN_INCLUDE_DIR}/mlir/Query`, links publicly with `MLIRFuncDialect` and `MLIRQueryMatcher`, and then calls `add_subdirectory(Matcher)`.

## Control Flow
CMake first declares the top-level query library and its dependencies, then descends into `Matcher` so the matcher target can be built. The public link to `MLIRQueryMatcher` makes matcher APIs available to query clients.

## Dependencies
The query library depends on the function dialect and matcher library. The matcher subdirectory provides parsing, registry, diagnostics, and matching implementation used by top-level query commands.

## Integration Points
MLIR query tools link `MLIRQuery` for command parsing and query execution. The target bridges user-facing query commands with the matcher engine.

## Risks
The top-level target references `MLIRQueryMatcher`, so target ordering through `add_subdirectory(Matcher)` must remain valid in the surrounding MLIR CMake system. Missing `MLIRFuncDialect` would break query code that assumes function-dialect support.

## Test/build signals
Build success of `MLIRQuery` and query tools validates this file. Query command tests that parse and run matchers validate the dependency on `MLIRQueryMatcher`.
