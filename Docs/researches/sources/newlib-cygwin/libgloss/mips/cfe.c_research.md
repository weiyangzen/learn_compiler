# Research: sources/newlib-cygwin/libgloss/mips/cfe.c

## Purpose
Console, exit, cache-flush, and initialization glue for programs running under Broadcom CFE firmware.

## Important APIs/data structures
Exports `__libcfe_init`, `__libcfe_exit`, `inbyte`, `outbyte`, `_flush_cache`, and global `__libcfe_echo_input`. It keeps the console handle in the private `cfe_conshandle`.

## Control flow
Startup receives firmware handle and callback entrypoint from `crt0_cfe.S`, initializes the CFE API dispatch layer, obtains the standard console handle, initializes memory limits, and returns the stack top. Input loops until one byte is read, maps carriage return to newline, and optionally echoes. Output retries while CFE reports zero bytes written and emits carriage return after newline.

## Dependencies
Depends on `cfe_api.h` and memory helpers from `cfe_mem.c`.

## Integration points
Called by `crt0_cfe.S` before `main`. `inbyte` and `outbyte` are the low-level hooks consumed by libgloss read/write paths and test harnesses.

## Risks
`outbyte` recurses for newline translation and assumes monitor writes eventually progress. `_flush_cache` ignores its range arguments because CFE only exposes whole-cache flushing.

## Test/build signals
Linking should resolve CFE API functions and memory hooks. Runtime signals are console I/O under CFE, warm-start exit, and successful stack placement from firmware memory enumeration.
