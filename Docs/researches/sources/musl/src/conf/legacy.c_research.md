# Research: sources/musl/src/conf/legacy.c

## Purpose
Provides legacy GNU/Linux sysinfo compatibility helpers for processor and physical-memory counts by forwarding to `sysconf`.

## Important APIs/Data Structures
The primary C symbols defined here are `get_nprocs_conf`, `get_nprocs`, `get_phys_pages`, `get_avphys_pages`. Weak aliases visible in the source are none visible in this file. Important compile-time helpers/macros are none visible in this file. The file has 23 source lines, so its build footprint is small within this subset.

## Control Flow
The control path is compact and local to this file: inputs are validated, constants or private state are consulted, and the result is returned or forwarded to lower-level helpers. Notable calls include none visible in this file.

## Dependencies
Direct includes: `sys/sysinfo.h`, `unistd.h`.

## Integration Points
Exports or defines `get_nprocs_conf`, `get_nprocs`, `get_phys_pages`, `get_avphys_pages` for the corresponding public or hidden libc interface. The report is based only on this assigned source file's visible implementation and include list.

## Risks
Incorrect constants or errno behavior are externally visible through POSIX conformance tests.

## Test/Build Signals
Build the musl object and run the public API tests that reach this translation unit.
