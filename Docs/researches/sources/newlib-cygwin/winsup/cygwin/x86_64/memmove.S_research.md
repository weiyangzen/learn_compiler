# Research: sources/newlib-cygwin/winsup/cygwin/x86_64/memmove.S

## Purpose
Thin wrapper that instantiates `bcopy.S` as x86_64 `memmove`.

## Important APIs/data structures
Defines `MEMMOVE` and includes `bcopy.S`, producing `memmove` with overlap-aware copy behavior and destination return value.

## Control flow
No local runtime flow beyond preprocessing; overlap detection and forward/backward copy paths live in `bcopy.S`.

## Dependencies
Depends on the common `bcopy.S` template and assembly macros.

## Integration points
Provides libc `memmove` for runtime and application code.

## Risks
Correctness depends on the template's overlap comparison and direction flag restoration.

## Test/build signals
Build assembles the template under `MEMMOVE`; runtime signal is overlap-focused memory tests.
