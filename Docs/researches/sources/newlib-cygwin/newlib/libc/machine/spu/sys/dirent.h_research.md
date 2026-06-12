# Research: sources/newlib-cygwin/newlib/libc/machine/spu/sys/dirent.h

## Purpose

`sources/newlib-cygwin/newlib/libc/machine/spu/sys/dirent.h` defines the SPU-local `dirent` and `DIR` structures used by directory APIs.

## Important APIs and Data Structures

- Important macros: `MAXNAMLEN`, `_SYS_DIRENT_H`.

## Control Flow

This file is consumed by inclusion or by the build system; there is no standalone runtime control flow beyond macro expansion, declarations, or exported assembly entry points.

## Dependencies

The file depends on newlib machine-port build and header inclusion conventions.

## Integration Points

This file contributes SPU machine-specific headers or utility code consumed by the rest of the SPU libc port.

## Risks

Numeric constants and structure layouts must remain ABI-compatible with SPU/Linux expectations.

## Test and Build Signals

Source size signal: 57 lines. header consumers should compile under C and C++ where guarded and validate ABI constants against target headers.
