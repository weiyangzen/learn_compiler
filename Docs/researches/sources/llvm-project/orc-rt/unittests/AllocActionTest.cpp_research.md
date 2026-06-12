# Research: sources/llvm-project/orc-rt/unittests/AllocActionTest.cpp

## Purpose
Tests allocation action execution and cleanup behavior for finalize/deallocate action pairs.

## Important APIs and Data Structures
Uses `AllocAction`, `AllocActionPair`, `ExecutorAddr`, `SPSAllocAction`, wrapper-function buffers, local action functions, and `MakeAllocAction` helpers.

## Control Flow
Each GoogleTest constructs actions or action pairs, invokes finalization/deallocation helpers, and checks completion, ordering, null-action handling, and failure cleanup.

## Dependencies
Depends on alloc-action headers, executor addresses, SPS serialization, `AllocActionTestUtils.h`, and GoogleTest.

## Integration Points
Validates the behavior consumed by `SimpleNativeMemoryMap::initialize` when object finalizers produce deallocation actions.

## Risks
Risks covered include leaked cleanup actions, failure paths not unwinding prior finalizers, and null finalizer/deallocator handling.

## Test and Build Signals
Signals are passing `AllocActionTest.*` cases in the `CoreTests` unit binary.
