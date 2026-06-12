# Research: sources/valgrind/none/tests/arm/intdiv.c

## Purpose
This ARM test validates integer divide instructions `udiv` and `sdiv`, including sign behavior, rounding toward zero, division by zero, and a signed overflow edge case.

## Important APIs/Data Structures
`Int` and `UInt` define signed and unsigned 32-bit values. `do_udiv32()` and `do_sdiv32()` are noinline wrappers that move operands through `r9`/`r10`, execute `udiv r3,r9,r10` or `sdiv r3,r9,r10`, and return `r3`. `test()` prints unsigned and signed results for one operand pair.

## Control Flow
`main()` calls `test()` for positive/negative combinations, non-exact divisions to check truncation, zero divisors, and `0x80000000 / -1`. Each call prints inputs and both result interpretations.

## Dependencies
The file depends on `<stdio.h>`, GCC ARM inline assembly, and a target supporting ARM integer divide instructions. `arm/Makefile.am` builds it for Cortex-A15 Thumb mode.

## Integration Points
`arm/Makefile.am` distributes `intdiv.stdout.exp` and `intdiv.vgtest`, includes `intdiv` in `check_PROGRAMS`, and sets `intdiv_CFLAGS = $(AM_CFLAGS) -g -mcpu=cortex-a15 -mthumb`.

## Risks
Division-by-zero behavior is architecture-specific for these instructions and expected here to produce zero. Running on an unsupported CPU or wrong compiler flags will fail assembly or execution. The signed overflow case is a key edge condition.

## Test/Build Signals
Success is deterministic stdout for each operand pair. Compile success confirms the selected toolchain accepts `udiv`/`sdiv`.
