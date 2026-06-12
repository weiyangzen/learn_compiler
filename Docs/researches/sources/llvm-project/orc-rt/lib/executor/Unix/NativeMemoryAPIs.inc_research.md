# Research: sources/llvm-project/orc-rt/lib/executor/Unix/NativeMemoryAPIs.inc

## Purpose
Provides Unix memory-management primitives included by `SimpleNativeMemoryMap.cpp`.

## Important APIs and Data Structures
Important internal APIs include `toNativeProtFlags`, `invalidateInstructionCache`, `hostOSMemoryReserve`, `hostOSMemoryProtect`, and `hostOSMemoryRelease`.

## Control Flow
Reserve maps anonymous memory with no access or platform-appropriate initial flags. Protect converts ORC memory protection flags to `mprotect` permissions and invalidates instruction cache for executable ranges. Release unmaps the reserved region.

## Dependencies
Depends on ORC-RT `Error`, `MemoryFlags`, `fcntl.h`, `string.h`, errno, and `sys/mman.h`; cache invalidation uses Apple or GCC/Clang builtins depending on platform.

## Integration Points
Integrated as the platform layer for `SimpleNativeMemoryMap` and through memory-map SPSCI tests.

## Risks
Risks include incorrect protection flag translation, page-alignment assumptions, executable cache coherency bugs, and platform differences in `mmap`/`mprotect` failure modes.

## Test and Build Signals
Signals are SimpleNativeMemoryMap tests, executable-memory initialization scenarios, and successful Linux/Apple compilation of cache-invalidation branches.
