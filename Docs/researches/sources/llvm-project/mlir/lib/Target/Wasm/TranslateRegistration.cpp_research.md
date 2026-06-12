# Research: sources/llvm-project/mlir/lib/Target/Wasm/TranslateRegistration.cpp

## Purpose
This file registers the Wasm-to-MLIR translation command used by `mlir-translate`.

## Important APIs/data structures
The only public entry point is `mlir::registerFromWasmTranslation`. It constructs a `TranslateToMLIRRegistration` named `import-wasm`.

## Control Flow
Registration installs a translation callback that receives an LLVM `SourceMgr` and `MLIRContext`, then calls `wasm::importWebAssemblyToModule`. The dialect registration callback inserts `wasmssa::WasmSSADialect` into the dialect registry so parsed output can materialize WasmSSA operations.

## Dependencies
The file depends on the WasmSSA dialect, MLIR dialect registry and owning op references, the Wasm importer API, and `mlir-translate` registration utilities.

## Integration Points
This is the command-line integration point for `TranslateFromWasm.cpp`. Tools linked with `MLIRTargetWasmImport` can expose `import-wasm` and return an owning MLIR module from a Wasm binary input.

## Risks
The callback delegates all validation to the importer. If the dialect registration callback is omitted or not linked, imported WasmSSA operations cannot be loaded correctly by the translation context.

## Test/build signals
Build signal is successful linkage with `MLIRTranslateLib` and `MLIRWasmSSADialect`. Functional signal is `mlir-translate --import-wasm` being listed and producing MLIR for a valid Wasm binary.
