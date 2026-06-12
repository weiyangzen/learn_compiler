# Research: sources/llvm-project/mlir/test/lib/Dialect/OpenACC/TestOpenACC.cpp

## Purpose
Aggregates registration for the OpenACC test passes in this folder.

## Important APIs/Data Structures
- Declares `registerTestPointerLikeTypeInterfacePass`, `registerTestRecipePopulatePass`, and `registerTestOpenACCSupportPass`.
- `registerTestOpenACC` calls the individual registration functions.

## Control Flow
When the test library initializes OpenACC test support, this file registers the pointer-like interface, recipe population, and support-analysis passes in sequence.

## Dependencies
- No external headers are included; it relies on forward declarations in the `mlir::test` namespace.

## Integration Points
- Built with the other OpenACC test files by `MLIROpenACCTestPasses`.
- Acts as the folder-level registration entry point.

## Risks
- Adding a new OpenACC test pass requires updating this aggregator or it will not be available to test tools.
- Because declarations are manual, signature drift would become a compile/link error.

## Test/Build Signals
Build/link signal is successful resolution of all three registration functions; runtime signal is availability of their pass arguments.
