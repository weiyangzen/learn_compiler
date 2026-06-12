# Research: sources/uclibc-ng/ldso/ldso/bfin/dl-syscalls.h

## Purpose
Provides Blackfin dynamic-loader syscall wrappers for SRAM allocation, SRAM free, DMA memcpy, and declares six-argument mmap support.

## Important APIs/Data Structures
Defines `_dl_sram_alloc`, `_dl_sram_free`, `and _dl_dma_memcpy wrappers when __NR_sram_alloc`, `__NR_sram_free`, `and __NR_dma_memcpy are available. Also defines __UCLIBC_MMAP_HAS_6_ARGS__`.

## Control Flow
There is no runtime control flow beyond inline syscall generation. Preprocessor guards expose wrappers only when the kernel syscall numbers exist.

## Dependencies
Depends on the loader syscall macro framework, kernel syscall number definitions, and Blackfin SRAM ABI used by `bfin/dl-inlines.h`.

## Integration Points
Called by the Blackfin special segment mapper to place code/data into L1/L2 SRAM and copy executable text via DMA.

## Risks
If syscall numbers are unavailable, special segment mapping may fail to link unless callers are conditionally excluded by the platform configuration. Kernel/user ABI mismatch would surface as allocation or copy failures during DSO mapping.

## Test/Build Signals
Build signals are presence of the syscall constants. Runtime signals are successful SRAM allocation/free and DMA copy paths when loading DSOs with Blackfin L1/L2 placement flags.
