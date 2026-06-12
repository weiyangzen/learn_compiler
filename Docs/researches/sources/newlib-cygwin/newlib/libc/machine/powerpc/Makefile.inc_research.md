# Research: sources/newlib-cygwin/newlib/libc/machine/powerpc/Makefile.inc

## Purpose

`sources/newlib-cygwin/newlib/libc/machine/powerpc/Makefile.inc` is the machine-directory build fragment for the PowerPC newlib libc port. It tells the surrounding automake-generated build which architecture-specific sources should override or supplement generic libc routines.

## Important APIs and Data Structures

The important build variable is `libc_a_SOURCES`, which appends `setjmp.S` unconditionally, AltiVec allocation/stdio vector files under `HAVE_POWERPC_ALTIVEC`, and SPE fixed-point/string/stdio files under `HAVE_POWERPC_SPE`. Any per-directory compiler or assembler settings in this fragment are part of the ABI contract for these files.

## Control Flow

The top-level newlib libc build includes this fragment while expanding the selected machine directory. Source names are appended, then automake compiles the resulting C and assembly files into `libc.a` for that target.

## Dependencies

It sets PowerPC-specific CPP include paths for libc stdio and stdlib internals, then uses `HAVE_POWERPC_ALTIVEC` and `HAVE_POWERPC_SPE` conditionals from configure.

## Integration Points

This file is the integration point between the configured `PowerPC` machine target and the libc archive. Symbols provided by the listed sources replace generic implementations of routines such as `setjmp`, memory primitives, formatted I/O helpers, or target startup support.

## Risks

A wrong source list can silently select generic code with the wrong ABI, omit required target symbols, or compile routines that are not valid for a configured ISA variant.

## Test and Build Signals

A successful target build should show the listed `%D%` sources in the `libc_a` compilation list. Conditional branches can be checked by configuring the target variant and inspecting generated make output.
