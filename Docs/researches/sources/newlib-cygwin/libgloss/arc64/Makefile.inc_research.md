# Research: sources/newlib-cygwin/libgloss/arc64/Makefile.inc

## Purpose

`arc64/Makefile.inc` defines ARC64 libgloss build products while reusing many ARC support sources.

## Important APIs and Data Structures

Key build variables are `libnsim.a`, `libhl.a`, `multilibtool_DATA`, `libobjs_a_SOURCES`, per-library source lists, and ARC64-specific `CFLAGS`/`CPPFLAGS`. Installed data includes `crt0.o`, `crti.o`, `crtn.o`, ARC helper object, and ARC specs.

## Control Flow

The fragment builds nSIM and hostlink libraries from shared `arc/` C sources, applies ARC64-specific flags where needed, installs ARC64 startup/fini/init objects, and includes common ARC specs data.

## Dependencies

It depends on ARC64 assembly sources in this directory and shared ARC sources under `arc/`.

## Integration Points

This file integrates ARC64 startup with existing ARC nSIM and hostlink syscall infrastructure.

## Risks

Shared ARC files must remain valid for ARC64 data sizes and calling conventions. The hostlink fstat compatibility limitation is handled by ARC stubs, but other ABI differences remain sensitive.

## Test and Build Signals

Build signals are successful ARC64 archives and startup objects. Link tests should validate both nsim and hostlink specs on ARC64.
