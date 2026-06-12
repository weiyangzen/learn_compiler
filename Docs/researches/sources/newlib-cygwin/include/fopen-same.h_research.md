# Research: sources/newlib-cygwin/include/fopen-same.h

## Purpose
Defines portable `fopen` mode strings for systems where text and binary modes are equivalent, such as Unix-like hosts.

## Important APIs/Data Structures
All logical binary and text macros map to plain modes without `b`: `FOPEN_RB`, `FOPEN_WB`, `FOPEN_AB`, update variants, and text variants all expand to `r`, `w`, `a`, `r+`, `w+`, or `a+`.

## Control Flow
No executable flow exists. A host configuration header includes this variant so callers can use abstract mode macros.

## Dependencies
None. It assumes the selected host treats byte streams and text streams identically, or that adding `b` would be undesirable.

## Integration Points
Used by portable file-opening code in binutils/GCC-style tools that share sources across Unix, DOS-like, and VMS hosts.

## Risks
Using this variant on a host with distinct text/binary translation can corrupt binary files. Direct inclusion by application code makes later host retargeting harder.

## Test/Build Signals
Signals include configure/build selection on Unix-like hosts and binary fixture tests that verify files opened through `FOPEN_RB`/`FOPEN_WB` retain exact bytes.
