# Research: sources/llvm-project/mlir/unittests/Dialect/OpenACC/OpenACCOpsTest.cpp

## Purpose
This file exercises custom builders and accessors for OpenACC dialect operations.

## Important APIs/Data Structures
It uses `OpenACCDialect`, `AsyncOnly`, `AsyncValue`, `WaitOnly`, `WaitValues`, loop gang/vector/worker attributes, `RoutineOp`, data entry/exit operations, `OpenACCMappableType`, and helper model `IntegerOpenACCMappableModel`.

## Control Flow
The fixture loads OpenACC, Arith, and MemRef dialects. Helper functions instantiate several ops with async, wait, num-gangs, vector-length, and data clause variants, then inspect generated operands and attributes. Routine tests validate bind-name extraction for string and symbol bind forms. Short builder tests cover data-entry and data-exit convenience builders, including no-var-ptr variants. The mappable type test attaches an interface model to integer types and verifies data-entry construction can use it.

## Dependencies
The file depends on OpenACC IR, Arith constants, MemRef types, diagnostics, MLIR context/value utilities, and GoogleTest.

## Integration Points
These tests guard the C++ construction API for OpenACC IR used by frontends and transformations that build operations programmatically.

## Risks
Builder overloads have many optional operands and attributes; regressions can swap operand segments, lose async/wait encodings, or mishandle routine bind forms.

## Test/Build Signals
Passing tests indicate OpenACC op builders produce internally consistent operands, attributes, and accessor results.
