# Research: sources/newlib-cygwin/newlib/libc/stdlib/efgcvt.c

## Purpose
`efgcvt.c` exposes legacy `ecvt`, `fcvt`, `gcvt` and float aliases by delegating to the buffer-based conversion helpers.

## Important APIs/Data Structures
`fcvt`, `fcvtf`, `gcvt`, `gcvtf`, `ecvt`, and `ecvtf` are exported. It declares `ecvtbuf`, `fcvtbuf`, and uses `_gcvt(_REENT, ...)`.

## Control Flow
`fcvt` and `ecvt` call their buffer helpers with `NULL` to use internal storage. Float variants convert to double and call the double APIs. `gcvt` manually emits a leading minus sign for negative values, reduces precision, then calls `_gcvt` with `g` formatting.

## Dependencies
It depends on `_ansi.h`, `reent.h`, `stdio.h`, `stdlib.h`, `local.h`, `ecvtbuf`, `fcvtbuf`, `_gcvt`, and `_REENT`.

## Integration Points
This file is the public API layer above `ecvtbuf.c`; it keeps the historical non-ANSI conversion functions available.

## Risks
The returned `ecvt`/`fcvt` storage is internal and overwritten by later calls. `gcvt` depends on caller-provided buffer capacity and adjusts precision when adding a minus sign.

## Test/Build Signals
Tests should cover double and float variants, negative `gcvt`, internal-buffer reuse, and consistency with `ecvtbuf`/`fcvtbuf` results.
