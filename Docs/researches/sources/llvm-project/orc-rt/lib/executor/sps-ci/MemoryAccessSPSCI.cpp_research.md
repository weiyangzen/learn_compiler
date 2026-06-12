# Research: sources/llvm-project/orc-rt/lib/executor/sps-ci/MemoryAccessSPSCI.cpp

## Purpose
Implements SPS wrapper functions for direct memory reads and writes in the executor process.

## Important APIs and Data Structures
Important functions include primitive write/read templates for `uint8_t`, `uint16_t`, `uint32_t`, `uint64_t`, pointer writes/reads, buffer writes/reads, string reads, wrapper entry points, and `addMemoryAccess`.

## Control Flow
Write wrappers deserialize address/value vectors and copy values into target memory before completing. Read wrappers deserialize address/size requests, copy memory into vectors or strings, serialize results, and return through wrapper-function callbacks. Registration adds all memory access wrapper symbols to a `SimpleSymbolTable`.

## Dependencies
Depends on `MemoryAccessSPSCI.h`, `SPSWrapperFunction`, `move_only_function`, C string copying, and vectors.

## Integration Points
Used by tests through `DirectCaller` and can be published during bootstrap for controller-side memory inspection or mutation.

## Risks
Risks include unsafe raw memory access, invalid pointers from serialized addresses, size mismatches, string reads without valid terminators if assumptions change, and endianness/type-width mismatches.

## Test and Build Signals
Signals are MemoryAccessSPSCITest cases for registration, primitive writes/reads, pointer access, buffer access, and string reads.
