# Research: sources/uclibc-ng/ldso/ldso/metag/metag_load_tp.S

## Purpose
Provides the Meta assembly helper `___metag_load_tp` for loading the thread pointer.

## Important APIs and Data Structures
Exports `___metag_load_tp`. The primary data is the architecture thread-pointer value used by TLS access.

## Control Flow
The helper is called as a function, reads or receives the Meta thread-pointer state according to the ABI, and returns it to the caller.

## Dependencies
Depends on `<features.h>`, `<sysdep.h>`, Meta assembly syntax, and the TLS ABI.

## Integration Points
Used by TLS runtime support and complements Meta TLS relocations in `metag/elfinterp.c`.

## Risks
A calling-convention mismatch or wrong thread-pointer source breaks TLS for all dynamically linked Meta programs.

## Test and Build Signals
Build signal is successful Meta assembly. Runtime signal is correct access to thread-local variables in a dynamically linked program.
