# Research: sources/newlib-cygwin/include/fopen-bin.h

## Purpose
Defines portable `fopen` mode strings for systems where binary and text files differ. It is intended for host-dependent configuration headers rather than direct application inclusion.

## Important APIs/Data Structures
Macros map logical open modes to strings: binary `FOPEN_RB`, `FOPEN_WB`, `FOPEN_AB`, `FOPEN_RUB`, `FOPEN_WUB`, `FOPEN_AUB` use `b`; text `FOPEN_RT`, `FOPEN_WT`, `FOPEN_AT`, `FOPEN_RUT`, `FOPEN_WUT`, `FOPEN_AUT` omit it.

## Control Flow
There is no control flow. Compile-time inclusion selects these mode-string constants for later calls to `fopen`, `freopen`, or `fdopen`.

## Dependencies
No headers are included. The constants rely on the C runtime accepting ANSI binary mode strings.

## Integration Points
Used by portability layers in binutils/GCC/newlib-style tools to avoid hardcoding mode strings across hosts.

## Risks
Including this file directly bypasses configuration selection between binary/same/VMS variants. Choosing the wrong variant can corrupt newline translation or cause open failures on strict C libraries.

## Test/Build Signals
Signals include platform builds selecting the expected `fopen-*` header and file I/O tests that verify binary reads/writes preserve byte values while text modes retain host text behavior.
