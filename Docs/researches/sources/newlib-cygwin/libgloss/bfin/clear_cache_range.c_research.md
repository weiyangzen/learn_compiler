# Research: sources/newlib-cygwin/libgloss/bfin/clear_cache_range.c

## Purpose
This file implements the Blackfin `__clear_cache_range` callback used by GCC/runtime code to flush instruction-related cache state for a memory range.

## Important APIs/Data Structures
It exports `void __clear_cache_range(char *beg, char *end)` with the `l1_text` attribute so the routine itself is placed in L1 text memory.

## Control Flow
The function walks from `beg` through `end`, issuing `FLUSH [%0++]` for each addressed cache line or unit as encoded by the processor. It then executes `SSYNC`, resets the pointer to `beg`, and walks the range again issuing `IFLUSH [%0++]`.

## Dependencies
It depends on Blackfin inline assembly and the `l1_text` section attribute. The comments identify hardware anomalies 05-00-0312 and 05-00-0419 as the reason for L1 placement.

## Integration Points
`Makefile.inc` builds this into both simulator and board BSP libraries. GCC can call it when generated code needs cache coherency after writing code or jump tables.

## Risks
The loop is inclusive (`ptr <= end`), so callers must provide the intended range convention. Running from non-L1 memory on affected parts would be unsafe, hence the attribute. Incorrect alignment assumptions may over-flush or under-flush depending on hardware semantics.

## Test/Build Signals
Compile checks should verify the compiler accepts `l1_text` and Blackfin assembly constraints. Runtime tests should cover self-modifying-code or trampoline cases where instruction fetch must observe newly written memory.
