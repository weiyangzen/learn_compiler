# Research: sources/llvm-project/orc-rt/unittests/SimpleNativeMemoryMapSPSCITest.cpp

## Purpose
Tests the SPS controller interface exported by `SimpleNativeMemoryMap`, ensuring memory-map operations can be invoked through serialized wrapper functions.

## Important APIs/data structures
Defines `TestSNMMSegment`, `TestSNMMInitializeRequest`, and custom `SPSSerializationTraits` for SPS segment and initialize request tags. Uses `SimpleNativeMemoryMap`, `SimpleSymbolTable`, `Session`, `SPSWrapperFunction`, `SPSAllocActionFunction`, `AllocActionPair`, `ExecutorAddr`, `MemProt`, and `DirectCaller`.

## Control flow
Fixture setup creates a `Session` and `SimpleNativeMemoryMap`, with the controller-interface symbols registered in `CI`. Helper methods call reserve, release, initialize, and deinitialize wrappers by symbol name. Full-pipeline tests reserve a slab, initialize a read-write segment with content and allocation/deallocation actions, verify sentinel values, then deinitialize and release.

## Dependencies
Depends on `orc-rt/sps-ci/SimpleNativeMemoryMapSPSCI.h`, memory flags, alloc action support, ORC session utilities, `AllocActionTestUtils.h`, and GoogleTest.

## Integration points
Validates the string-named SPS exports consumed by controller code: `orc_rt_ci_sps_SimpleNativeMemoryMap_*`.

## Risks
The tests use raw addresses and OS page-sized reservations, so failures may reflect alignment, protection, or lifetime mistakes. Serialization traits intentionally cover outbound requests, not full bidirectional generic decoding.

## Test/build signals
Passing confirms controller-facing memory-map RPCs preserve results, propagate nested `Expected`/`Error` state, and run finalize/deallocate actions in the expected order.
