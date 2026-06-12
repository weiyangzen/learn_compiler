# Research: sources/llvm-project/offload/include/OpenMP/OMPT/Callback.h

## Purpose
This header declares OMPT callback registration and invocation support shared by target-independent and lower-level offload runtimes.

## Important APIs and Data Structures
When `OMPT_SUPPORT` is enabled, it defines callback iteration macros, `performIfOmptInitialized`, `performOmptCallback`, `IdInterfaceTy`, callback function declarations for target events, and externs for `lookupCallbackByCode`, `lookupCallbackByName`, `initializeLibrary`, `finalizeLibrary`, `connectLibrary`, and `Initialized`.

## Control Flow
Runtime code uses `performIfOmptInitialized` to guard OMPT-only work and `performOmptCallback` to call registered callbacks when function pointers are non-null. Initialization receives lookup functions from the higher runtime layer and finalization tears down the tool connection.

## Dependencies
It depends on `omp-tools.h` and OMPT event macro definitions available from OpenMP tooling headers. Without `OMPT_SUPPORT`, the guard macro compiles to an empty statement.

## Integration Points
This file connects libomp, libomptarget, and plugins for target OMPT callbacks. `Interface.h` builds higher-level RAII dispatch on top of these declarations.

## Risks
The entire API is compile-gated; builds without `OMPT_SUPPORT` silently remove instrumentation. Callback declarations depend on event macro availability and naming consistency with OpenMP tooling headers.

## Test and Build Signals
OMPT-enabled builds should compile callback declarations and run target OMPT tests. Non-OMPT builds should verify that instrumentation sites compile away.
