# Research: sources/newlib-cygwin/libgloss/mips/cfe_mem.c

## Purpose
Default memory allocator support for CFE-hosted programs. It discovers usable RAM, chooses stack top and stack size, and provides `get_mem_info` for `sbrk` compatibility.

## Important APIs/data structures
Exports `__libcfe_meminit`, `__libcfe_stack_top`, and `get_mem_info`. Uses local `struct s_mem`, external `_end`, static `memtop`, and static `stack_size`.

## Control flow
Initialization uses weak `__libcfe_mem_limit` when supplied; otherwise it enumerates CFE memory arenas until it finds an available block containing `_end`, falling back to 1 MiB beyond `_end`. It then obtains stack size from weak `__libcfe_stack_size` or defaults to 32 KiB and aligns both values to 32 bytes.

## Dependencies
Depends on `cfe_api.h` and CFE memory enumeration.

## Integration points
Called by `__libcfe_init`; `get_mem_info` feeds the generic low-level allocator path.

## Risks
The default search assumes `_end` and the program are in KSEG0/KSEG1 and maps physical addresses using 29-bit segment bits. Pointer arithmetic on `void *` relies on compiler extensions.

## Test/build signals
Runtime validation should confirm heap size and stack top on CFE memory maps, custom memory-limit hooks, and fallback behavior when `cfe_enummem` fails.
