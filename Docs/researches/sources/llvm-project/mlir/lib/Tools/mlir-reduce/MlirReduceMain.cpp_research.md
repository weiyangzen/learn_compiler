# Research: sources/llvm-project/mlir/lib/Tools/mlir-reduce/MlirReduceMain.cpp

## Purpose
This file implements the reusable main routine for `mlir-reduce`. It parses an input MLIR test case, configures a reduction pass pipeline, optionally splits input into chunks, and writes reduced output.

## Important APIs/data structures
The exported function is `mlir::mlirReduceMain(int argc, char **argv, MLIRContext &context)`. It uses `PassPipelineCLParser`, `PassManager`, `registerReducerPasses`, `parseSourceFileForTool`, `splitAndProcessBuffer`, and `ToolOutputFile`. Options include positional input, `-o`, `-no-implicit-module`, `-allow-unregistered-dialect`, and optional-valued `-split-input-file`.

## Control Flow
The function sets up command-line options and LLVM initialization, registers reducer passes, parses a pass pipeline, and handles help. It configures dialect permissiveness, opens output and input files, then defines a chunk function that parses a buffer, constructs a pass manager anchored to the parsed operation name, adds the requested pipeline, clones the operation, runs the pipeline, prints the result, and keeps the output. If splitting is enabled, the chunk function is applied independently to each split buffer; otherwise it is applied once.

## Dependencies
It depends on MLIR parser, pass manager, reducer passes, file utilities, parse utilities, tool utilities, LLVM InitLLVM, source manager, and output-file support.

## Integration Points
`CMakeLists.txt` packages this as `MLIRReduceLib`. The reducer pass registry and pass pipeline parser are the key extension points for reduction behavior. Split processing uses MLIR tool utility conventions shared with other command-line tools.

## Risks
The code prints through `output->os()` inside `chunkFn` rather than the `os` parameter, so output routing depends on the captured output file. `output->keep()` is called per successful chunk; failures before that leave output unkept. The parse pipeline is reconstructed per chunk, and failures stop processing.

## Test/build signals
Tests should cover normal reduction, split input behavior, no-implicit-module parsing, unregistered dialect parsing, output file creation, and pass-pipeline parse failures. Build signals come from linking parser, pass, reducer, and support libraries.
