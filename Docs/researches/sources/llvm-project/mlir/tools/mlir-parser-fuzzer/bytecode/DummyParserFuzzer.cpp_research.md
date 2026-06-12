# Research: sources/llvm-project/mlir/tools/mlir-parser-fuzzer/bytecode/DummyParserFuzzer.cpp

## Purpose
This file provides a normal `main` for the bytecode parser fuzzer so it can be built and run without linking libFuzzer.

## Important APIs/data structures
- External C symbols `LLVMFuzzerTestOneInput` and `llvmFuzzerInitialize` are provided by the fuzzer implementation.
- `llvm::runFuzzerOnInputs` drives the fuzzer entry point over command-line inputs.

## Control flow
`main` forwards `argc`, `argv`, the test callback, and initializer to `runFuzzerOnInputs`, then returns its status.

## Dependencies
It depends on `llvm/FuzzMutate/FuzzerCLI.h` and the companion bytecode fuzzer source for the actual fuzzer callbacks.

## Integration points
The file is referenced as `DUMMY_MAIN` in the bytecode fuzzer CMake target and enables deterministic smoke testing of the fuzzer binary outside libFuzzer.

## Risks
The external function signatures must match libFuzzer conventions and the implementation file. This file has no parsing logic; failures are delegated entirely to the linked fuzzer callback.

## Test/build signals
Successful linking means the callback symbols were found. Running the binary with file inputs should dispatch those inputs through `LLVMFuzzerTestOneInput`.
