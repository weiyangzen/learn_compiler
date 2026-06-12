# Research: sources/valgrind/none/tests/mips64/fpu_load_store.c

## Purpose
This file tests MIPS64 floating-point load and store instructions through Valgrind. It covers aligned `ldc1`, `lwc1`, `sdc1`, and `swc1`, plus pre-r6 indexed forms `ldxc1`, `lwxc1`, `sdxc1`, and `swxc1`.

## Important APIs/data structures
The test uses data and helpers from `macro_load_store.h`: `reg_val1`, `reg_val2`, `reg_val_zero`, `init_reg_val2()`, `init_reg_val_zero()`, and the macros `TEST3`, `TEST3w`, `TEST4`, `TEST5`, `TEST5w`, and `TEST6`. `RegWord`, `N`, and `FMT_REGWORD` are pulled through the included support headers.

## Control flow
`main()` is guarded by `__mips_hard_float`. It computes byte ranges from `sizeof(int)` and `sizeof(unsigned long long)`, initializes the second register-value array, then runs load loops over `reg_val1` and `reg_val2`. Doubleword loads step by 8 bytes; word loads step by 4 bytes. On pre-r6 targets it repeats equivalent indexed-load tests. Store coverage resets the zero destination array before each store instruction family, stores source values through FPU registers, and prints the resulting memory word. Pre-r6 indexed stores are included under the ISA guard.

## Dependencies
The file includes `stdio.h`, `pub_core_basics.h`, and `macro_load_store.h`. Within the listed files, the macro header owns all inline assembly, print formats, and register-value arrays. `pub_core_basics.h` is only observed as an include and is not otherwise researched here.

## Integration points
This driver is one of the primary consumers of `macro_load_store.h`'s FPU-specific macros. It links the generic load/store data fixtures to Valgrind's MIPS64 FPU instruction decoder tests and should align with endian- and ISA-specific expected stdout files.

## Risks
The test is skipped on soft-float. Indexed FPU instructions are skipped on r6, so r6 coverage is intentionally smaller. Because the macros inspect values by moving through FPU registers, failures may reflect either memory instruction handling or FPU register transfer handling. Endianness affects the expected values for word and doubleword loads.

## Test/build signals
Successful hard-float compilation and an exact stdout match for `fpu_load_store` are the key signals. Expected-output variants should differ by endianness and ISA revision, especially around indexed instruction sections.
