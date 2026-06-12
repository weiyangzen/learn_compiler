# Research: sources/llvm-project/mlir/lib/Target/Cpp/TranslateRegistration.cpp

## Purpose
This file registers the MLIR-to-C++ translation with the MLIR translation framework. It exposes command-line options that tune C++ emission and wires required dialects into the translation registry.

## Important APIs/data structures
The key API is `mlir::registerToCppTranslation()`. It creates static `llvm::cl::opt` options: `declare-variables-at-top` and `file-id`. It constructs a `TranslateFromMLIRRegistration` named `mlir-to-cpp`.

## Control Flow
Calling `registerToCppTranslation()` initializes the command-line options and registers a translation callback. The callback invokes `emitc::translateToCpp(op, output, declareVariablesAtTop, fileId)`. A dialect registry callback inserts `cf::ControlFlowDialect`, `emitc::EmitCDialect`, and `func::FuncDialect`.

## Dependencies
The file depends on ControlFlow, EmitC, and Func dialect headers, `mlir/Target/Cpp/CppEmitter.h`, `mlir/Tools/mlir-translate/Translation.h`, and LLVM command-line support.

## Integration Points
Tools that call this registration function, typically via MLIR translation registration aggregation, gain the `mlir-to-cpp` translation command. The options are consumed by `TranslateToCpp.cpp` through the callback arguments.

## Risks
Command-line options are static and process-global; duplicate registration would be problematic. Dialect registry entries must cover every operation the emitter supports. Option names are user-facing and should remain stable for scripts/tests.

## Test/build signals
`mlir-translate --mlir-to-cpp` availability, option parsing tests, and translation tests are direct signals. Link errors would indicate missing target dependencies from CMake.
