# Research: sources/newlib-cygwin/libgloss/pa/crt0.S

## Purpose
Provides the HP PA process entry point `$START$`, clears BSS, sets up the data pointer, calls `main`, and supplies a breakpoint-based `_exit`.

## Important APIs/Data Structures
Exports `$START$`, `_exit`, and `_sr4export`; imports `main`, `_bss_start`, and `_end`. It uses PA registers such as `%r3`/`%r4` for BSS iteration and `%dp` setup plus assembler-space directives for code/data imports.

## Control Flow
Startup computes the BSS range, zeros it word by word, loads the address of `main`, branches to it through the PA calling sequence, and falls into `_exit` after `main` returns. `_exit` raises a breakpoint exception and then loops by returning to itself if the monitor resumes execution.

## Dependencies
Depends on linker-defined `_bss_start` and `_end`, the C `main` symbol, PA assembler/import syntax, and a monitor/debugger that treats `break` as termination.

## Integration Points
Built as `crt0.o` by the PA makefile and linked before user code for OP50N/W89K targets.

## Risks
Incorrect linker symbols or section ordering can leave BSS uncleared or corrupt memory. The breakpoint-only exit path assumes debugger/monitor handling and is not a hosted OS exit.

## Test/Build Signals
Assembly and link of `crt0.o`, plus successful PA board test links that reach `main`, are the primary signals.
