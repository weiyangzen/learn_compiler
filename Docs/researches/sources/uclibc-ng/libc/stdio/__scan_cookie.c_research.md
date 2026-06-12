# Research: sources/uclibc-ng/libc/stdio/__scan_cookie.c

## Purpose
Build selector for scan-cookie helpers from `_scanf.c`.

## Important APIs/Data Structures
Defines `L___scan_cookie and includes _scanf.c`, `producing __init_scan_cookie`, `__scan_getc`, `and __scan_ungetc`.

## Control Flow
Compilation is controlled entirely by the `L_*` macro; the included implementation exposes only the selected helper body and its static tables for that object.

## Dependencies
Depends on `_scanf.c` plus all headers and configuration gates used by that selected section.

## Integration Points
These selector files keep the large scanf implementation split into linkable objects while sharing one source body.

## Risks
Risks are duplicate or missing symbols if `L_*` names drift from `_scanf.c`, and hidden helper ABI changes affect all scanf variants.

## Test/Build Signals
Build signal is successful creation of the selected object and successful links of `vfscanf`/`vsscanf`; runtime coverage comes from scanf numeric/spec/cookie tests.
