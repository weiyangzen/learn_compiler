# Research: sources/newlib-cygwin/libgloss/nds32/vh.h

## Purpose
This NDS32 header defines virtual-hosting `BREAK` service numbers and macro families for wrappers with different errno conventions.

## Important APIs/Data Structures
Macros/constants: `_VH_H`, `VH_FOPEN`, `VH_FREOPEN`, `VH_FCLOSE`, `VH_FFLUSH`, `VH_FREAD`, `VH_FWRITE`, `VH_FGETC`, `VH_FGETS`, `VH_FPUTC`, `VH_FPUTS`, `VH_UNGETC`, `VH_FTELL`, `VH_FSEEK`, `VH_REWIND`, `VH_CLEARERR`, `VH_FEOF`, `VH_FERROR`, `VH_REMOVE`, `VH_TMPFILE`, plus 17 more. Declared data/functions: none visible in this file.

## Control Flow
`TYPE0` through `TYPE3` generate functions that execute a reserved `BREAK`, inspect the return value according to the operation type, optionally call `VH_GETERR`, and store errno via `_impure_ptr`.

## Dependencies
It depends on a virtual-hosting monitor that implements the `0x7f00` service range and on Newlib reentrancy layout through `_impure_ptr`.

## Integration Points
NDS32 wrappers include this header when `__NDS32_VH__` is defined.

## Risks
Choosing the wrong `TYPE*` macro produces incorrect errno behavior for the wrapped operation.

## Test/Build Signals
No standalone unit test is present in this file. Build validation should confirm that NDS32 `Makefile.inc` includes this in `libgloss.a` or installs it as CRT support, and runtime validation should exercise the exported symbol under the matching simulator/monitor.
