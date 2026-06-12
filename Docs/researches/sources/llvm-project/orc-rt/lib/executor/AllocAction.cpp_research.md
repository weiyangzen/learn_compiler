# Research: sources/llvm-project/orc-rt/lib/executor/AllocAction.cpp

## Purpose
Implements allocation finalization/deallocation action helpers used by native memory initialization.

## Important APIs and Data Structures
`runFinalizeActions`, `runDeallocActions`, `AllocAction`, `AllocActionPair`, and wrapper-function buffers carrying serialized addresses.

## Control Flow
Finalization runs each allocation action in order, converts successful returned buffers into deallocation actions, and on failure runs accumulated deallocations before returning the error. Deallocation actions are run in reverse order so cleanup unwinds initialization.

## Dependencies
Depends on `AllocAction.h`, `ScopeExit.h`, and wrapper-function/error machinery.

## Integration Points
Used by `SimpleNativeMemoryMap::initialize`, SPS alloc-action serialization, and alloc-action unit tests.

## Risks
Risks include cleanup order regressions, dropped deallocation actions after partial failure, and mismatched action signatures or address buffer encoding.

## Test and Build Signals
Signals are AllocAction and SPSAllocAction unit tests covering default construction, success, failure, null finalize/dealloc, and action-pair serialization.
