# Research: sources/llvm-project/mlir/unittests/Dialect/OpenACC/OpenACCUtilsCGTest.cpp

## Purpose
This file tests OpenACC code generation utility helpers.

## Important APIs/Data Structures
Important APIs are `getDataLayout`, `buildComputeRegion`, `DataLayoutSpecAttr`, `IRMapping`, `IRRewriter`, OpenACC compute ops, launch arguments, and region input mapping.

## Control Flow
The fixture loads OpenACC, Arith, DLTI, Func, GPU, and SCF dialects. Data-layout tests cover default layout allowance, default rejection, null operations, and explicit DLTI specs on modules. Compute-region tests build empty regions, regions with launch arguments, and regions with input arguments that must map source block arguments to new compute-region block arguments.

## Dependencies
The file depends on `OpenACCUtilsCG.h`, OpenACC IR, DLTI, Arith, Func, GPU, SCF, builtin modules/types, IR mapping, and GoogleTest.

## Integration Points
These helpers are used by OpenACC lowering paths that materialize compute regions and need a target data layout for pointer-size-sensitive codegen.

## Risks
Incorrect mapping of input arguments can clone invalid regions. Data-layout fallback policy must distinguish "no spec but default allowed" from hard failure.

## Test/Build Signals
Passing tests show compute-region construction produces valid regions and data-layout discovery follows the expected fallback rules.
