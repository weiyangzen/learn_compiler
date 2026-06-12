# Research: sources/llvm-project/mlir/test/lib/Dialect/OpenACC/TestOpenACCSupport.cpp

## Purpose
Implements a pass for exercising OpenACC support analysis over function bodies and memory operations.

## Important APIs/Data Structures
- `TestOpenACCSupportPass` is a FuncOp pass.
- Uses `OpenACCSupport.h` analysis helpers and OpenACC dialect operations.
- Depends on Func and MemRef dialect IR.

## Control Flow
The pass runs over the current function and queries OpenACC support information for operations/values, printing or diagnosing the support status visible to tests.

## Dependencies
- Func IR, MemRef IR, OpenACC analysis support, OpenACC dialect, and Pass support.

## Integration Points
- Registered by `registerTestOpenACCSupportPass()` and called from `registerTestOpenACC()`.
- Built in `MLIROpenACCTestPasses`.

## Risks
- Output depends on analysis decisions about what is supported by OpenACC constructs.
- Tests can be brittle if support diagnostic wording changes.

## Test/Build Signals
Test signal is support-analysis output for marked OpenACC/memref IR.
