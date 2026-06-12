# Research: sources/newlib-cygwin/libgloss/microblaze/xil_malloc.c

## Purpose
Xilinx standalone heap allocator implementation for MicroBlaze.

## Important APIs/Data Structures
Defines allocator APIs `xil_malloc`, `xil_free`, `xil_realloc`, `xil_calloc`, `xil_msize`, `xil_malloc_verify`, `xil_malloc_debug`, and `xil_mstats`. Core structure is `M_HEADER` with flags, debug level, and size; globals include `freelist`, `alloclist`, `zeroblock`, allocation counters, debug flags, and sentinel constants.

## Control Flow
Allocation rounds size/alignment, searches free lists, obtains memory with `xil_sbrk`, sets headers/sentinels, and tracks allocation lists. Free validates headers/sentinels and returns blocks to size-indexed free lists. Realloc allocates/copies/frees as needed. Debug verification scans free and allocated lists.

## Dependencies
Depends on `xil_sbrk`, `memcpy`, `memset`, and optionally diagnostic output via printf-like support.

## Integration Points
Alternative allocator for Xilinx standalone environments, separate from or overriding standard newlib malloc depending on link choices.

## Risks
Global allocator state is not thread-safe. Corruption checks are custom and can abort through `die`. The fixed free-list sizing and standalone `sbrk` pool may not match all memory maps.

## Test/Build Signals
Allocator tests should cover malloc/free/realloc/calloc, sentinel corruption detection, free-list reuse, and out-of-memory from `xil_sbrk`.
