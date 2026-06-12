# Research: sources/newlib-cygwin/libgloss/arc/Makefile.inc

## Purpose

`arc/Makefile.inc` defines the ARC libgloss build products for simulator, hostlink, UART board support, startup objects, specs, and linker scripts.

## Important APIs and Data Structures

Key build variables are `libnsim.a`, `libhl.a`, `libuart_8250.a`, board UART archives, `multilibtool_DATA`, `libobjs_a_SOURCES`, and per-library source and `CPPFLAGS` lists. Installed data includes `crt0.o`, `gcrt0.o`, `arc-main-helper.o`, specs files, and board linker scripts.

## Control Flow

The fragment appends several libraries to `multilibtool_LIBRARIES`, assigns source lists for each runtime flavor, installs startup/spec/linker data, and marks startup assembly plus helper C sources for object generation.

## Dependencies

It depends on Automake fragment tokens, ARC source files in this directory, board setup files, and linker/spec files adjacent to the listed sources.

## Integration Points

This is the selection point that lets specs choose nSIM hostlink, MetaWare hostlink, 8250 UART, or board-specific initialization while sharing startup and heap/profiling helpers.

## Risks

Risks are incorrect source grouping or missing install data causing specs to link an incomplete runtime. Reused files like `sbrk.c` and `mcount.c` must remain compatible across all listed libraries.

## Test and Build Signals

Build signals are successful creation of all ARC archives, startup objects, specs, and linker scripts. Link tests should validate nSIM, hostlink, UART, and board specs each resolve required libc hooks.
