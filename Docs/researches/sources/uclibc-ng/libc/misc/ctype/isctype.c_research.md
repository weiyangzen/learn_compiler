# Research: sources/uclibc-ng/libc/misc/ctype/isctype.c

## Purpose

`sources/uclibc-ng/libc/misc/ctype/isctype.c` is a compile-selector translation unit for `isctype`. It defines `L_isctype` and includes `ctype.c` so the build emits the glibc-compatible helper that tests an arbitrary ctype mask.

## Important APIs/Data Structures

- Selector macro: `L_isctype`.
- Exported API: `int isctype(int c, int mask)`.
- Shared implementation: `CTYPE_BODY(NAME, c, mask)` in `ctype.c`.
- Build gate: normally selected with `UCLIBC_HAS_CTYPE_TABLES`.

## Control Flow

The preprocessor selects the `L_isctype` block in `ctype.c`. The generated function applies the same configured domain policy used by the fixed ctype predicates, but the caller supplies the mask rather than using a hard-coded `_IS*` class.

## Dependencies

The file depends on `ctype.c`, ctype mask definitions, and feature symbols controlling table use and domain checking.

## Integration Points

`isctype` integrates compatibility code that wants a generic mask-based predicate with the same table and locale infrastructure used by the standard ctype functions.

## Risks

The caller-supplied mask can request nonsensical combinations. Domain handling changes with enforced, checked, or unsafe ctype configuration, so invalid inputs may abort, return zero, or index directly.

## Test/Build Signals

Build signals are a single `isctype` symbol when table support enables this selector. Tests should cover valid masks, combined masks, EOF, negative inputs, and invalid-domain behavior for the configured policy.
