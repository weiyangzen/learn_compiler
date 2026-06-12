# Research: sources/valgrind/none/tests/ppc64/lsw.c

## Purpose

`lsw.c` tests PowerPC string load/store instructions: `lswi`, `lswx`, `stswi`, and `stswx`. It uses small heap buffers and inline assembly to confirm byte movement across multiple general-purpose registers and memory for fixed and XER-controlled string lengths.

## Important APIs and Data Structures

- `announce(char *str)` prints section separators for each instruction case.
- `main()` owns two buffers, `a1` as the source string and `a2` as the output buffer.
- Inline assembly blocks exercise `lswi` with count 8, `lswi` with count 9, `lswx` with XER byte count 11, `stswi` with count 8, `stswi` with count 17, and `stswx` with XER byte count 11.
- The `"b"` register constraint is used for base/index inputs because the file comment notes it avoids register `r0`, whose use as a base can mean zero in PowerPC addressing forms.

## Control Flow

`main()` allocates two buffers and initializes `a1` with a mixed-case string. For the `lswi` cases, assembly loads bytes from `a1` into registers `r3` through `r5`, stores those registers to `a2`, then C prints the resulting string and the first twelve byte values. For `lswx`, it sets XER to 11, loads from `a1 + 16`, stores the loaded registers, and prints bytes. The `stswi` and `stswx` cases first load registers from `a1`, then store selected byte counts into zeroed output buffers and print the resulting strings.

## Dependencies

The file depends on `malloc()`, `calloc()`, `free()`, `strcpy()`, `printf()`, and ppc inline assembly for string load/store instructions and `mtxer`. It assumes byte order and instruction semantics matching the ppc64 big-endian test configuration. `Makefile.am` conditionally builds `lsw` only for ppc64 big-endian Linux.

## Integration Points

`Makefile.am` includes `lsw` in `check_PROGRAMS` under the big-endian platform conditional and distributes its expected stdout/stderr/test descriptor. This file provides focused coverage for string instructions that are not built on little-endian configurations in this harness.

## Risks

The test relies on raw register effects and memory layout, so clobber lists must stay accurate. The `"b"` constraint is important; allowing `r0` for address operands could change the effective address. The program prints strings from buffers after partial register stores, so zero-initialization is required in store-string cases to terminate output. There is no cleanup for the final allocation before exit, which is harmless for the short-lived test but should not be copied into long-running code.

## Test/Build Signals

Build success requires assembler support for `lswi`, `lswx`, `stswi`, `stswx`, and `mtxer` under the gated ppc64 big-endian configuration. Runtime success is the sequence of announced sections with deterministic strings and byte dumps for the first three load cases and deterministic stored strings for the three store cases.
