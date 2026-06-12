# Research: sources/llvm-project/orc-rt/lib/executor/SimpleNativeMemoryMap.cpp

## Purpose
Implements a session service that reserves, initializes, protects, deinitializes, and releases native memory slabs for executor-side code and data.

## Important APIs and Data Structures
Key APIs are `SimpleNativeMemoryMap::Create`, `reserve`, `release`, `releaseMultiple`, `initialize`, `deinitialize`, `deinitializeMultiple`, `onDetach`, `onShutdown`, and helpers for slab lookup and deallocation-action recording.

## Control Flow
Reserve validates page-size multiples and calls platform memory reserve. Initialize copies content, zero-fills, sets memory protection, runs finalize actions, and records deallocation actions under the standard-lifetime base. Deinitialize runs recorded deallocations. Release tears down an entire slab. Multi-operation helpers process vectors recursively while reporting individual errors.

## Dependencies
Depends on `SimpleNativeMemoryMap.h`, `Session.h`, `AllocAction`, memory flags, and platform `Unix/NativeMemoryAPIs.inc` on Linux/Apple.

## Integration Points
Exposed through SimpleNativeMemoryMap SPSCI wrappers and used by bootstrap/runtime memory-management tests. It relies on `Session::processInfo()` for page-size alignment.

## Risks
Risks include memory leaks on initialization failure, the explicit TODO about not resetting/uncommitting pages on deinitialize, bad slab-base detection, protection mistakes for executable memory, and deallocation actions running in the wrong order.

## Test and Build Signals
Signals are SimpleNativeMemoryMap and SimpleNativeMemoryMapSPSCI tests, AllocAction tests, and platform build success for mmap/mprotect/cache-invalidation paths.
