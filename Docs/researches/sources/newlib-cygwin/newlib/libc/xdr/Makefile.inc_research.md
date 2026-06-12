# Research: sources/newlib-cygwin/newlib/libc/xdr/Makefile.inc

## Purpose
Build fragment for RPC XDR serialization objects and conditional VAX floating-point support.

## Important APIs/Data Structures
Build variables/rules: `libc_a_SOURCES`, `EXTRA_DIST`. Source/object mentions: `xdr_private.c`, `xdr.c`, `xdr_float.c`, `xdr_array.c`, `xdr_mem.c`, `xdr_rec.c`, `xdr_reference.c`, `xdr_sizeof.c`, `xdr_stdio.c`, `xdr_float_vax.c`.

## Control Flow
The fragment contributes object/source lists to the parent newlib make graph. Notable entries include `xdr_private.c`, `xdr.c`, `xdr_float.c`, `xdr_array.c`, `xdr_mem.c`, `xdr_rec.c`, `xdr_reference.c`, `xdr_sizeof.c`, `xdr_stdio.c`, `xdr_float_vax.c`, so integration happens through build inclusion rather than runtime calls.

## Dependencies
parent Automake/newlib make include machinery; RPC `<rpc/xdr.h>` stream operation table and `xdr_private.h` helpers.

## Integration Points
Included by the higher-level newlib build so these sources become part of the selected libc target library.

## Risks
Risk is mainly omission or wrong object ordering: a missing wrapper may surface only as target link failures, while stale build variables can silently exclude required runtime support.

## Test/Build Signals
Build signal: configure/build the relevant newlib target and verify the listed objects appear in the archive. There are no local runtime tests in this fragment. Source footprint: 38 lines in the listed source file.
