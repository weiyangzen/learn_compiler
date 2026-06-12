# Research: sources/valgrind/memcheck/tests/ppc64/Makefile.am

## Purpose

`ppc64/Makefile.am` wires 64-bit PowerPC Memcheck instruction tests into the automake harness. It parallels the ppc32 makefile but builds with 64-bit flags and distributes ppc64-specific expected output, including little-endian variants.

## Important APIs and Data Structures

Important automake variables include `dist_noinst_SCRIPTS`, `EXTRA_DIST`, `check_PROGRAMS`, `power_ISA2_05_CFLAGS`, `BUILD_FLAGS_ISA_2_07`, `ISA_2_07_FLAG`, and `power_ISA2_07_CFLAGS`.

## Control Flow

Automake includes the common tool-test makefile, lists distributed filters and expected outputs, builds `power_ISA2_05` and `power_ISA2_07`, and conditionally defines ISA 2.07 build flags when `HAS_ISA_2_07` is true.

## Dependencies

It depends on top-level Valgrind automake support, `@FLAG_M64@`, PowerPC compiler/assembler support, and adjacent `.c`, `.vgtest`, and `.exp` files.

## Integration Points

This makefile is the ppc64 entry point for `make check`, connecting the Power instruction sources with Valgrind's test runner and output filtering.

## Risks

Endian-specific expected files must remain synchronized with generated output. The ISA 2.07 conditional must protect toolchains that cannot assemble Power8-oriented instructions.

## Test and Build Signals

Successful signals are 64-bit builds using `@FLAG_M64@`, correct conditional `HAS_ISA_2_07` behavior, and expected stdout matches for both standard and little-endian variants.
