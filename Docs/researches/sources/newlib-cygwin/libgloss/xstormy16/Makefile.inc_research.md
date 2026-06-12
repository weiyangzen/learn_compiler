# Research: sources/newlib-cygwin/libgloss/xstormy16/Makefile.inc

## Purpose

This automake fragment defines Xstormy16 startup objects, simulator libraries, EVA application support, and the EVA GDB stub image.

## Important APIs/Data Structures

- Installs `crt0.o`, `crti.o`, and `crtn.o`.
- Builds `libsim.a` from `syscalls.S`, `sim_malloc_start.s`, and `isatty.c`.
- Builds `libeva_app.a` from no-filesystem stubs and `eva_app.c`.
- Builds `eva_stub.elf` from `xstormy16_stub.c` and `crt0_stub.s`, then converts it to `eva_stub.hex`.

## Control Flow

Automake expands the source/archive/program lists. The stub executable is linked with `-nostartfiles` and `eva_stub.ld`; `objcopy -O ihex` produces the hex image.

## Dependencies

It depends on top-level libgloss automake variables, the Xstormy16 linker scripts referenced here, and the files listed in this work item.

## Integration Points

This is the build integration point separating simulator syscalls from EVA board application and stub support.

## Risks

The generated hex image depends on a successful ELF link. Source-list changes can create duplicate symbols between simulator and EVA variants.

## Test/Build Signals

Build signals are `libsim.a`, `libeva_app.a`, `eva_stub.elf`, and `eva_stub.hex` with the expected object membership.
