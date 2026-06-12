# Research: sources/uclibc-ng/libuargp/argp-fs-xinl.c

## Purpose

`argp-fs-xinl.c` emits out-of-line definitions for extern-inline argp formatted-stream helpers.

## Important APIs/Data Structures

Important items are `ARGP_FS_EI`, the forced `__OPTIMIZE__` include of `argp-fmtstream.h`, and the disabled weak-alias block for public names.

## Control Flow

The file undefines and redefines optimization macros so `argp-fmtstream.h` emits function bodies for inline helpers such as putc, puts, write, margin setters, and point accessors.

## Dependencies

It depends on `argp-fmtstream.h` and optional `config.h`.

## Integration Points

It integrates with builds where callers need real symbols in addition to header inlines, especially for non-inlined references from argp code.

## Risks

Macro manipulation is delicate: changing `ARGP_FS_EI` or `__OPTIMIZE__` behavior can either suppress needed definitions or create duplicate inline bodies. Weak aliases are deliberately disabled in this uClibc file.

## Test/Build Signals

Signals are successful libuargp linkage with no unresolved `__argp_fmtstream_*` helper symbols.
