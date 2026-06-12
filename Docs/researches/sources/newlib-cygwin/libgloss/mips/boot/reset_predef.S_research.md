# Research: sources/newlib-cygwin/libgloss/mips/boot/reset_predef.S

## Purpose
Predefined-config version of the reset boot sequence. It uses `predef.h` macros to skip or include cache, TLB, and memory-copy operations based on compile-time CP0 information.

## Important APIs/data structures
Exports `__reset_vector`, `__cpu_init`, and boot exception vectors. Uses static macros such as `HCI`, `ILINE_ENC`, `DLINE_ENC`, `SLINE_ENC`, `MEM_MAPPED_L2C`, and `HAVE_TLB`, plus weak hooks matching `reset.S`.

## Control flow
After reset/NMI handling, it optionally runs `__core_check`, initializes CP0, conditionally initializes L2/L3 and L1 caches, switches K0 cacheability, optionally initializes TLB, runs boot hooks, copies flash to RAM when not XIP, then enters `_start` through `eret`.

## Dependencies
Depends on local `predef.h`, MIPS assembly headers, linker symbols for flash/RAM boundaries, and external boot routines such as `__init_cp0`, `__init_icache`, and `__init_tlb`.

## Integration points
Pairs with predefined cache/TLB startup objects. It is selected when the build system can supply static CP0 Config values for the target.

## Risks
Compile-time configuration drift can omit necessary hardware initialization. Conditional uncached address conversion depends on `ILINE_ENC`, so incorrect cache presence data can corrupt copy behavior.

## Test/build signals
Preprocessor failures in `predef.h` catch missing Config constants. Runtime validation should cover HCI and non-HCI builds, XIP, L2 cached initialization, and targets with no L1 or no TLB.
