# Research: sources/newlib-cygwin/newlib/libc/machine/nds32/Makefile.inc

## Purpose

`sources/newlib-cygwin/newlib/libc/machine/nds32/Makefile.inc` is the machine-directory build fragment for the NDS32 newlib libc port. It tells the surrounding automake-generated build which architecture-specific sources should override or supplement generic libc routines.

## Important APIs and Data Structures

The important build variable is `libc_a_SOURCES`, which appends `abort.c`, `setjmp.S`, `strcmp.S`, `strcpy.S`, and, unless V3M, `memcpy.S` plus `memset.S`. Any per-directory compiler or assembler settings in this fragment are part of the ABI contract for these files.

## Control Flow

The top-level newlib libc build includes this fragment while expanding the selected machine directory. Source names are appended, then automake compiles the resulting C and assembly files into `libc.a` for that target.

## Dependencies

The `IS_NDS32_ISA_V3M` conditional omits the machine `memcpy` and `memset` sources for AndeStar ISA V3M.

## Integration Points

This file is the integration point between the configured `NDS32` machine target and the libc archive. Symbols provided by the listed sources replace generic implementations of routines such as `setjmp`, memory primitives, formatted I/O helpers, or target startup support.

## Risks

A wrong source list can silently select generic code with the wrong ABI, omit required target symbols, or compile routines that are not valid for a configured ISA variant.

## Test and Build Signals

A successful target build should show the listed `%D%` sources in the `libc_a` compilation list. Conditional branches can be checked by configuring the target variant and inspecting generated make output.
