# Research: sources/newlib-cygwin/libgloss/sparc/cache.c

## Purpose
This file implements SPARClite cache control routines, including DANlite-specific handling and instruction-cache flushing for debugger breakpoints.

## Important APIs/Data Structures
It exports `cache_off`, `cache_on`, and `flush_i_cache`; internally it uses `is_danlite`. Important constants are `DIAG`, `ICCR`, `ICD`, `DCD`, and `CE`.

## Control Flow
`is_danlite` caches a PSR implementation/version check. `cache_off` disables cache via ASR `DIAG` on DANlite or ASI writes on older SPARClite. `cache_on` flushes and enables cache, clearing valid bits for older parts. `flush_i_cache` either writes the DANlite flush ASI or clears instruction-cache banks if enabled.

## Dependencies
It includes `sparclite.h` for `read_psr`, `read_asr`, `write_asr`, `read_asi`, and `write_asi` macros. It depends on SPARClite memory and ASI register behavior.

## Integration Points
Debugger stubs call `flush_i_cache` after patching breakpoints. Board support can call `cache_on` or `cache_off` during startup or tests.

## Risks
Cache register behavior differs between MB8683x and MB8686x/DANlite. The code intentionally avoids disabling DANlite D-cache because comments say it crashes the machine, so assumptions here are hardware-sensitive.

## Test/Build Signals
Build signals are SPARC compilation with ASI/ASR inline assembly support. Runtime tests should verify breakpoints become visible after patching and cache enable/disable does not hang target hardware.
