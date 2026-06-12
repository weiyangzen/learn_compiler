# Research: sources/valgrind/none/tests/arm/ldrt.c

## Purpose
This Thumb-mode ARM test validates unprivileged load/store variants with immediate offsets: `ldrt`, `strt`, `strbt`, `ldrht`, `ldrsht`, `strht`, `ldrbt`, and `ldrsbt`.

## Important APIs/Data Structures
`UInt` is the common 32-bit value type. Noinline helpers each wrap one instruction form and force fixed registers in inline assembly. Heap byte buffers initialized with incremental values provide deterministic little-endian memory layouts for word, byte, and halfword accesses.

## Control Flow
`main()` allocates and initializes buffers, calls each helper, and prints actual results alongside expected constants. It tests loads from offset 132, stores at offset 132, byte and halfword stores, unsigned byte/halfword loads, and signed byte/halfword extension.

## Dependencies
The file depends on `<stdio.h>`, `<malloc.h>`, GCC ARM inline assembly, Thumb encoding support, and little-endian memory layout. The header comment says it should be compiled as Thumb because the current Valgrind support handles the T1 `ldrt` encoding.

## Integration Points
`arm/Makefile.am` distributes `ldrt.stdout.exp` and `ldrt.vgtest`, includes `ldrt` in `check_PROGRAMS`, and sets `ldrt_CFLAGS = $(AM_CFLAGS) -g -mcpu=cortex-a8 -mthumb`.

## Risks
Wrong ISA mode can test the wrong encoding or fail assembly. The expected word values assume little-endian byte order. Manual memory allocation/free patterns are straightforward but repeated.

## Test/Build Signals
Successful stdout consists of `result is ... (should be ...)` lines matching every helper. Build flags are a critical signal because Thumb mode is part of the intended coverage.
