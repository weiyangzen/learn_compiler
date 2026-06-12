# Research: sources/llvm-project/polly/test/ScopInfo/multidim_invalid_dimension.ll
## Purpose
Confirms that a candidate region with an invalid multidimensional access dimension is rejected as an invalid SCoP. Source comment signal: Make sure we don't crash trying delinearize the memory access

## Important APIs/Data Structures
- Defined IR function(s): `@f(ptr %arg, i32 %arg1, i32 %arg2, i32 %arg3)`.

## Control Flow
- Control labels show the modeled region shape: `bb4`, `bb14`.
- Instruction mix relevant to ScopInfo: 1 phi, 1 getelementptr, 1 load, 0 store, 0 call, 0 srem, 0 zext, 1 sext, 0 bitcast.
- FileCheck anchors the model with: `Invalid Scop!`.

## Dependencies
- LLVM `opt` with `%loadNPMPolly` and Polly custom pass pipelines from the `RUN:` lines.
- LLVM FileCheck validates the printed SCoP text and, for some tests, transformed IR labels.
- The target datalayout in the IR fixes pointer and element-size interpretation for access modeling.
- Important Polly/opt flags: `-S`.

## Integration Points
- Lives under `polly/test/ScopInfo`, so it integrates with LLVM lit as a Polly ScopInfo regression test rather than production code.
- The IR entry point(s) under test are `@f`.

## Risks
- A change that accepts this region would mask an invalid-dimensionality/rejection regression.
- Dimension folding, parameter ordering, or subscript decomposition can change printed `MemRef_*` shapes and invalidate downstream Polly assumptions.

## Test/Build Signals
- RUN command(s): `RUN: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s | FileCheck %s`.
- There are 2 FileCheck directive lines. Representative expectations: `region: 'bb4 => bb14'`; `Invalid Scop!`.
- The expected result includes `Invalid Scop!`, so a successful test run depends on rejection, not optimization.
