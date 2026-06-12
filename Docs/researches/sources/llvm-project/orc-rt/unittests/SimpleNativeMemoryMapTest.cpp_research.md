# Research: sources/llvm-project/orc-rt/unittests/SimpleNativeMemoryMapTest.cpp

## Purpose
Tests direct `SimpleNativeMemoryMap` behavior for reservation, initialization, deinitialization, release, page-size validation, error reporting, and shutdown cleanup.

## Important APIs/data structures
Uses `SimpleNativeMemoryMap::Create`, `reserve`, `releaseMultiple`, `initialize`, `deinitializeMultiple`, `onDetach`, and `onShutdown`. The `InitializeRequest` contains `Segment` entries and `AllocActionPair` finalize/deallocate hooks created with `MakeAllocAction`.

## Control flow
Most tests create a `Session`, then a memory map, issue asynchronous operations with futures, and inspect sentinel values. The full pipeline reserves address space, initializes a segment at an offset, copies initial content, executes finalize actions, then deinitializes and verifies deallocation actions. Negative tests release or deinitialize unknown addresses and check `Session::reportError`.

## Dependencies
Depends on `orc-rt/SimpleNativeMemoryMap.h`, `SPSAllocAction.h`, `Session.h`, test utilities, futures, vectors, strings, and GoogleTest.

## Integration points
This is the direct API counterpart to the SPS controller-interface tests. It verifies service-like shutdown hooks used by `Session` teardown.

## Risks
Large reservations, page-size assumptions, raw pointer arithmetic, and memory protection transitions can be platform-sensitive. Error tests require errors to be both returned and reported.

## Test/build signals
Passing confirms direct memory-map lifecycle operations, allocation actions, validation failures, and detach/shutdown cleanup behavior.
