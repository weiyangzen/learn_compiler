# Research: sources/uclibc-ng/libc/stdio/__psfs_parse_spec.c

## Purpose
Build selector for scanf format-spec parsing from `_scanf.c`.

## Important APIs/Data Structures
Defines `L___psfs_parse_spec` and includes `_scanf.c`, producing `__psfs_parse_spec`.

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
