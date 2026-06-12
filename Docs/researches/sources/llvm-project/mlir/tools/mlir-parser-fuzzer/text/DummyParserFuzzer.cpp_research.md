# Research: sources/llvm-project/mlir/tools/mlir-parser-fuzzer/text/DummyParserFuzzer.cpp

## Purpose
This file supplies a regular `main` for the text parser fuzzer, allowing command-line input replay without libFuzzer.

## Important APIs/data structures
- External C callbacks `LLVMFuzzerTestOneInput` and `llvmFuzzerInitialize` are declared.
- `llvm::runFuzzerOnInputs` implements file-input replay.

## Control flow
`main` passes process arguments and fuzzer callbacks to LLVM's fuzzer CLI helper and returns its result.

## Dependencies
It depends on `llvm/FuzzMutate/FuzzerCLI.h` and the companion text fuzzer implementation.

## Integration points
The file is used by CMake as the dummy main for `mlir-text-parser-fuzzer`.

## Risks
The declared symbols must be provided by the linked fuzzer source. Any callback behavior is outside this file.

## Test/build signals
Link success proves callback availability. Running the resulting binary on files should replay them through the text parser callback.
