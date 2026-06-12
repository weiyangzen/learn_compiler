# Research: sources/llvm-project/mlir/lib/Target/Wasm/CMakeLists.txt

## Purpose
This CMake file defines the MLIR translation library that imports WebAssembly into the WasmSSA dialect.

## Important APIs/data structures
The declared target is `MLIRTargetWasmImport`. Its sources are `TranslateRegistration.cpp` and `TranslateFromWasm.cpp`. It exposes additional headers from `${MLIR_MAIN_INCLUDE_DIR}/Target/Wasm`.

## Control Flow
CMake evaluates this file when the Wasm target directory is added. `add_mlir_translation_library` creates the library, compiles the importer and registration implementation, and records public link dependencies for consumers.

## Dependencies
The target links publicly against `MLIRWasmSSADialect`, `MLIRIR`, `MLIRSupport`, and `MLIRTranslateLib`. These dependencies match the source files: the importer builds WasmSSA IR and the registration file hooks into the translation framework.

## Integration Points
This target is the build-level integration point for the `import-wasm` translation. Any tool that wants Wasm import registration must link this library or a library that includes it.

## Risks
Because the link dependencies are public, dependency churn here can affect downstream tools. Missing the WasmSSA dialect dependency would compile-fail or link-fail the importer. Missing `MLIRTranslateLib` would break registration linkage.

## Test/build signals
Primary signal is that the `MLIRTargetWasmImport` target configures, compiles, and links. Functional signal is that a built translation tool has the `import-wasm` registration available and can import valid WebAssembly binaries.
