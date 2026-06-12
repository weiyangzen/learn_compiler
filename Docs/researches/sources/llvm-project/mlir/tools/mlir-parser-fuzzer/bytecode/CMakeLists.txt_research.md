# Research: sources/llvm-project/mlir/tools/mlir-parser-fuzzer/bytecode/CMakeLists.txt

## Purpose
This CMake file builds the MLIR bytecode parser fuzzer.

## Important APIs/data structures
- `LLVM_LINK_COMPONENTS` requests `FuzzerCLI` and `Support`.
- `add_llvm_fuzzer(mlir-bytecode-parser-fuzzer ... DUMMY_MAIN DummyParserFuzzer.cpp)` creates the fuzzer target with a standalone dummy main.
- `mlir_target_link_libraries` links parser and IR support libraries.

## Control flow
CMake declares link components, creates the fuzzer target from the fuzzer implementation plus dummy main, and links `MLIRIR`, `MLIRParser`, and `MLIRSupport`.

## Dependencies
It depends on LLVM's fuzzer CMake helpers and MLIR parser/IR libraries.

## Integration points
The dummy main allows sanity testing without libFuzzer, while the fuzzer entry point supports normal fuzzing infrastructure.

## Risks
Missing `DUMMY_MAIN` would make non-libFuzzer builds harder to test. Missing parser libraries would prevent linking the parser entry point.

## Test/build signals
Successful build produces `mlir-bytecode-parser-fuzzer` and can run it against input files through LLVM's `FuzzerCLI` path.
