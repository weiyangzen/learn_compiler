# Research: sources/llvm-project/mlir/tools/mlir-parser-fuzzer/text/CMakeLists.txt

## Purpose
This CMake file builds the MLIR text parser fuzzer.

## Important APIs/data structures
- `LLVM_LINK_COMPONENTS` requests `FuzzerCLI` and `Support`.
- `add_llvm_fuzzer(mlir-text-parser-fuzzer ... DUMMY_MAIN DummyParserFuzzer.cpp)` declares the target.
- `mlir_target_link_libraries` links `MLIRIR`, `MLIRParser`, and `MLIRSupport`.

## Control flow
CMake configures link components, creates the fuzzer target from text parser fuzzer sources and a dummy main, then links MLIR parser dependencies.

## Dependencies
It depends on LLVM fuzzer helper infrastructure and MLIR parser/IR support.

## Integration points
The target complements the bytecode parser fuzzer by covering textual MLIR inputs.

## Risks
If the target is not linked with parser support, the fuzzer callback cannot parse MLIR text. If the dummy main is removed, non-libFuzzer smoke tests become less convenient.

## Test/build signals
Successful build produces `mlir-text-parser-fuzzer`, runnable against input files through the dummy main path.
