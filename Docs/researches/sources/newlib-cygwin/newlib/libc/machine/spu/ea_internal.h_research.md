# Research: sources/newlib-cygwin/newlib/libc/machine/spu/ea_internal.h

## Purpose
Provides private helpers for SPU effective-address memory and POSIX-like wrappers, including service opcodes, 128-byte cacheline alignment helpers, EA compatibility aliases, and EA integer conversion macros.

## Important APIs/Data Structures
Important macros/constants include `__EA_INTERNAL_H`, `JSRE_POSIX1_SIGNALCODE`, `SPE_POSIX1_FTOK`, `SPE_POSIX1_MMAP`, `SPE_POSIX1_MUNMAP`, `SPE_POSIX1_MREMAP`, `SPE_POSIX1_MSYNC`, `SPE_POSIX1_SHMGET`, `SPE_POSIX1_SHMCTL`, `SPE_POSIX1_SHMAT`, `SPE_POSIX1_SHMDT`, `SPE_POSIX1_SHM_OPEN`, `SPE_POSIX1_SHM_UNLINK`, `JSRE_LIBEA_SIGNALCODE`, `SPE_LIBEA_CALLOC`, `SPE_LIBEA_FREE`, `SPE_LIBEA_MALLOC`, `SPE_LIBEA_REALLOC`, `SPE_LIBEA_POSIX_MEMALIGN`, `PAD_INT`, `PAD_LONG`, `ROUND_UP_NEXT_128`, `ROUND_DOWN_128`, `COMPAT_EA_ALIAS`, `__cache_fetch_dirty_all`, `eavoid_to_ul`, `eavoid_to_ull`, `ull_to_eavoid`, `ul_to_eavoid`. Inline helper APIs include `round_down_128_ea`, `round_up_next_128_ea`, `three_way_min`.

## Control Flow
Callers include this header, round effective addresses to cacheline boundaries, calculate per-iteration transfer sizes, create 32-bit or 64-bit compatibility aliases, and marshal EA values for PPE-side service calls.

## Dependencies
Depends on `<ea.h>`, SPU cache conventions, `__EA32__`/`__EA64__` address-size conditionals, inline assembler constraints, and the JSRE/SPE service code numbering used by the host side.

## Integration Points
Integrated by all assigned EA allocation, mmap, read/write, and memory routines, where it keeps alignment and symbol aliases consistent across 32-bit and 64-bit EA builds.

## Risks
Risks include subtle pointer truncation or extension bugs, cacheline rounding off-by-one errors, and alias names that must exactly match compatibility expectations.

## Test/Build Signals
Build signals are successful compilation for both EA32 and EA64 modes. Runtime signals are correct behavior for unaligned EA pointers, cacheline-boundary transfers, and compatibility symbol resolution.
