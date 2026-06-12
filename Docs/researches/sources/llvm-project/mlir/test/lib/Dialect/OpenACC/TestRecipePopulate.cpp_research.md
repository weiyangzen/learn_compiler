# Research: sources/llvm-project/mlir/test/lib/Dialect/OpenACC/TestRecipePopulate.cpp

## Purpose
Tests OpenACC recipe population by creating and populating recipe operations of a requested type.

## Important APIs/Data Structures
- Option `recipe-type` selects which recipe form to populate.
- `TestRecipePopulatePass` is a FuncOp pass.
- Uses OpenACC builders and `createAndPopulate`-style helper logic.

## Control Flow
The pass walks the function, finds suitable marker operations/values, and creates OpenACC recipe operations according to `recipe-type`, populating their bodies with generated IR.

## Dependencies
- Arith, Func, MemRef, OpenACC dialect, Builders, Pass support, and LLVM command-line options.

## Integration Points
- Registered by `registerTestRecipePopulatePass()` and called from the OpenACC aggregator.
- Built in `MLIROpenACCTestPasses`.

## Risks
- Recipe output depends on marker placement and selected type; missing markers may produce no useful output.
- Generated bodies need dependent dialects available in the test context.

## Test/Build Signals
Test signal is newly populated OpenACC recipe IR in the function.
