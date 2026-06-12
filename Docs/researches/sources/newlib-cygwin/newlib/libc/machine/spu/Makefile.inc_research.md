# Research: sources/newlib-cygwin/newlib/libc/machine/spu/Makefile.inc

## Purpose
Defines the SPU machine-specific source list for the newlib libc archive, including local stdio shims, memory/string routines, timer support, setjmp, and optional effective-address support.

## Important APIs/Data Structures
The main data structure is `libc_a_SOURCES`, with entries such as `setjmp.S`, `assert.c`, `clearerr.c`, `creat.c`, `fclose.c`, `feof.c`, `ferror.c`, `fflush.c`, `fgetc.c`, `fgetpos.c`, `fgets.c`, `fileno.c`, `fiprintf.S`, `fiscanf.S`, `fopen.c`, `fprintf.S`, `fputc.c`, `fputs.c`, `fread.c`, `freopen.c`, `fscanf.S`, `fseek.c`, `fsetpos.c`, `ftell.c`, `fwrite.c`, `getc.c`, `getchar.c`, `gets.c`, `iprintf.S`, `iscanf.S`, `memcmp.c`, `memcpy.c`, plus 98 more. Optional EA/profiling sources are gated by `HAVE_SPU_EA`: `True`.

## Control Flow
The build fragment appends unconditional SPU sources first, then conditionally appends EA memory, EA POSIX-like I/O, and profiling support when the configure test enables effective-address support.

## Dependencies
Depends on automake include expansion, `%D%` directory substitution, the configure result `HAVE_SPU_EA`, and all source files named in the fragment.

## Integration Points
This file is the build integration point that makes the SPU machine implementations override or supplement generic newlib libc objects.

## Risks
Risks include source-list drift, accidentally building EA-dependent files without the cache/EA headers, or omitting assembly shims needed by the C stdio wrappers.

## Test/Build Signals
Build signals are generated make rules that include the listed objects, correct behavior of the `HAVE_SPU_EA` conditional, and a successful SPU libc archive link without duplicate or missing symbols.
