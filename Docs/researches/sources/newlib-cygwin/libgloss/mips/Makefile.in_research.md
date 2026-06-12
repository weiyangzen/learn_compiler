# Research: sources/newlib-cygwin/libgloss/mips/Makefile.in

## Purpose
Makefile template for MIPS libgloss board support packages, HAL, boot objects, tests, and installation.

## Important APIs/Data Structures
Defines object groups such as `GENOBJS`, `IDTOBJS`, `PMONOBJS`, `CFEOBJS`, `UHIOBJS`, `HALOBJ`, `BOOTOBJ`, `CM3OBJ_IMPL`, and target archives like `libidt.a`, `libpmon.a`, `libcfe.a`, `libuhi.a`, `libhal.a`, and `libcm3_impl.a`.

## Control Flow
Configure substitutes tool paths and target lists. `all` builds CRTs, `test.o`, and configured BSP archives. Archive rules collect object groups. Test rules link sample images and produce S-record/disassembly outputs. Install rules copy CRTs, BSPs, linker scripts, headers, boot/hal/uhi sources, and helper rules.

## Dependencies
Depends on autoconf variables from `acinclude.m4`, binutils/newlib build tree tools, MIPS compiler flags, linker scripts, and many source files outside this subset.

## Integration Points
Central build integration for all MIPS libgloss monitor variants and boot support. The listed boot files are included through `BOOTOBJ`/HAL-related archive construction.

## Risks
Object-list duplication or stale target substitutions can omit required board support. The file references many sources not in this work item, so local research should not infer their internals.

## Test/Build Signals
Successful `make all` builds the configured CRTs and BSP archives; `pmon-test`, `idt-test`, and `cfe-test` link checks provide broad smoke coverage.
