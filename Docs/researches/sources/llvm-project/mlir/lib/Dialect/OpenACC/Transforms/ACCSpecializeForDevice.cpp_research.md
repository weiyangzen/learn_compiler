# Research: sources/llvm-project/mlir/lib/Dialect/OpenACC/Transforms/ACCSpecializeForDevice.cpp

## Purpose
Removes or rewrites OpenACC host-side constructs when code is being specialized for device execution.

## Important APIs/data structures
The pass `ACCSpecializeForDevice` populates patterns through `populateACCSpecializeForDevicePatterns`. It uses reusable patterns from `ACCSpecializePatterns.h`: replacement-with-var conversions, erase conversions, declare-enter conversion, and region unwrap conversions.

## Control Flow
For functions marked as specialized ACC routines, the pass applies all device-specialization patterns to the full function. For normal functions, it collects ACC dialect operations nested inside compute constructs while excluding the compute construct itself, then applies patterns only to that existing worklist. Pattern population replaces data entry ops with host variable operands, erases exit/unstructured/runtime ops, unwraps structured data and compute regions, and preserves private/reduction/firstprivate/cache as valid device constructs.

## Dependencies
Depends on Func, OpenACC dialect, specialization pattern definitions, and greedy rewriting.

## Integration Points
Runs after data/routine materialization enough that device bodies no longer need host-side OpenACC management ops. It is also invoked indirectly by pipelines that specialize outlined device functions.

## Risks
For non-specialized functions, only pre-collected operations are rewritten with existing-op strictness to avoid unwrapping parent compute constructs; missing nested operations introduced by rewrites may remain. Pattern correctness lives in the shared specialization-pattern header, not this file.

## Test/build signals
Tests should verify whole-function routine specialization, scoped compute-region specialization, non-removal of parent compute ops in normal functions, data op replacement, region unwrapping, and runtime op erasure.
