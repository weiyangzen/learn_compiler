# Research: sources/valgrind/none/tests/ppc32/lsw.c

## Purpose

`lsw.c` tests PowerPC string load/store word instructions: `lswi`, `lswx`, `stswi`, and `stswx`. It focuses on byte counts around special cases, especially count `8`, and indexed forms whose transfer count comes from XER.

## Important APIs and Data Structures

- `announce` prints a section header for each instruction case.
- `a1` is the source string buffer allocated with `malloc`.
- `a2` is the destination/inspection buffer, repeatedly reallocated or zeroed with `malloc`/`calloc`.
- Inline assembly explicitly clobbers `r3` through `r8` as needed and uses the `"b"` constraint for address operands to avoid `r0` addressing hazards.

## Control Flow

`main` allocates two buffers, copies a mixed-case source string into `a1`, and then runs six sections:

1. `lswi` with byte count `8`, stores `r3`-`r5` into `a2`, then prints the string view and first 12 bytes.
2. `lswi` with byte count `9`, using the same inspection pattern.
3. `lswx`, after setting XER to `11` and using index `16`.
4. `stswi` with byte count `8`, after loading 19 bytes with `lswi`.
5. `stswi` with byte count `17`.
6. `stswx`, after setting XER to `11`, loading indexed source bytes, and storing to an indexed destination.

## Dependencies

- `<stdio.h>`, `<stdlib.h>`, and `<string.h>`.
- GCC inline assembly and PPC register constraints.
- PPC assembler support for `lswi`, `lswx`, `stswi`, `stswx`, `mtxer`, and integer stores.

## Integration Points

This standalone test provides expected stdout for Valgrind PPC string-word instruction emulation. It complements the broader instruction harness by covering uncommon string load/store instructions and byte-count edge cases.

## Risks

- These instructions have unusual register-spanning behavior, so clobber lists must stay accurate.
- The test prints `a2` as a C string; missing zero initialization in some sections could expose stale bytes, though byte dumps provide the stronger signal.
- Memory allocated for `a1` is not freed before process exit; this is acceptable for a short test but relevant if reused in another context.
- The `lswx`/`stswx` cases rely on XER transfer count being set exactly before the instruction.

## Test and Build Signals

Successful output is grouped under headers for `lswi n == 8`, `lswi n /= 8`, `lswx`, `stswi n == 8`, `stswi n /= 8`, and `stswx`. The byte dumps after load cases show whether the expected number of source bytes crossed through registers into memory.
