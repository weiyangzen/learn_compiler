# Research: sources/newlib-cygwin/libgloss/sparc/erc32-crt0.S

## Purpose
This is the ERC32/SIS simulator startup file for SPARC libgloss.

## Important APIs/Data Structures
It exports `start` and `_exit`, references `__stack`, `__bss_start`, `_end`, `__fix_ctors`, `main`, and `exit`, and defines an `environ` data word.

## Control Flow
Startup sets `%sp`/`%fp` from `__stack`, clears BSS, leaves disabled data relocation code untouched, calls `__fix_ctors`, calls `main`, then C library `exit`. `_exit` loads magic value `0xdeadd00d` into `%o1` and traps with `ta 0` to halt SIS.

## Dependencies
It includes `asm.h` and depends on ERC32/SIS trap semantics, linker symbols, and `fixctors.c` for constructor-table byte swapping.

## Integration Points
`Makefile.inc` builds this as `erc32-crt0.o` and links it with `liberc32.a` and ERC32 tests.

## Risks
The halt path is simulator-specific. Data relocation is disabled, so the linker script must arrange initialized data. Constructor fixing is a workaround for broken little-endian a.out targets and should not be removed casually.

## Test/Build Signals
Build signals are assembly/link with `elfsim.ld`. Runtime validation is an ERC32 simulator run reaching `main`, handling constructors, and halting with the expected magic trap.
