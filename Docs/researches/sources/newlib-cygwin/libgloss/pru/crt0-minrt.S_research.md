# Research: sources/newlib-cygwin/libgloss/pru/crt0-minrt.S

## Purpose
Minimal PRU startup for very small runtimes: set entry `_start`, call `main`, then halt.

## Important APIs/Data Structures
Exports `_start` and imports `main`. It uses PRU registers only enough to issue `call main` and a terminal `halt`.

## Control Flow
Execution enters `_start`, calls user `main`, and executes `halt` when `main` returns.

## Dependencies
Depends on the linker selecting this startup object and on PRU hardware/simulator support for `halt`.

## Integration Points
Installed as `crt0-minrt.o` by the PRU make fragment for programs that do not need full constructor/destructor handling.

## Risks
C++ constructors, destructors, argument setup, and libc finalization are intentionally absent.

## Test/Build Signals
Assembly of `crt0-minrt.o` and a PRU program reaching `main` then halting are the relevant signals.
