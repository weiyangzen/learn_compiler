# Research: sources/llvm-project/mlir/lib/CAPI/IR/CMakeLists.txt

## Purpose
This CMake file defines the main upstream MLIR C API IR library, `MLIRCAPIIR`. It collects the core C wrappers for affine expressions/maps, builtin attributes/types, diagnostics, dialect handles, extensible dialects, integer sets, IR objects, pass management, and support helpers.

## Important APIs/data structures
The key build API is `add_mlir_upstream_c_api_library`. The source list is the data structure that determines which C API implementation files become part of `MLIRCAPIIR`. The linked libraries are `MLIRBytecodeWriter`, `MLIRIR`, `MLIRParser`, `MLIRSupport`, and `MLIRPass`.

## Control Flow
CMake evaluates the library declaration, compiles the listed `.cpp` translation units, and links them with the declared public dependencies. Downstream C API libraries can then link `MLIRCAPIIR` to reuse the exported core handles and helpers.

## Dependencies
This target depends publicly on core MLIR IR, parser, bytecode writer, support, and pass infrastructure. The source list also assumes generated/public C headers and C++ wrapper headers are available through the enclosing MLIR build configuration.

## Integration Points
`MLIRCAPIIR` is the foundational C API library for the other C API subsets in this work item. `MLIRCAPIInterfaces`, target translation wrappers, register-everything wrappers, and transform C APIs depend on its handle wrapping, context, operation, attribute, type, diagnostic, and pass-manager functions.

## Risks
Adding a source here without the corresponding link dependency can cause missing symbols or fragile transitive dependency assumptions. Removing or omitting a source breaks exported C API coverage even if headers still declare the functions. Because this is a public C API library, source membership changes can affect language bindings.

## Test/build signals
The primary signal is successful configuration and build of `MLIRCAPIIR` and any downstream C API libraries that link it. Linker errors are likely to reveal missing dependencies; C API integration tests reveal missing translation units or ABI mismatches.
