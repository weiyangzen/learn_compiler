# Research: sources/newlib-cygwin/libgloss/m68k/sim-crt0.S

## Purpose
Startup object for M68K simulator/COFF-style programs, preparing stack, BSS, constructors, `main`, and `exit`.

## Important APIs/Data Structures
`start`, `environ`, external `main`, `exit`, `atexit`, `__INIT_SECTION__`, `__FINI_SECTION__`, `__stack`, `__bss_start`, `_end`.

## Control Flow
Startup optionally loads `sp` from `__stack`, creates a frame, clears BSS bytewise, registers finalizers, invokes init code, calls `main(0, argv, environ)`, and passes the return value to `exit`.

## Dependencies
Depends on `asm.h` PIC/name macros, linker-script symbols, and newlib lifecycle hooks.

## Integration Points
This is the first executable code for simulator-linked applications and connects linker layout to C runtime initialization.

## Risks
Stack defaulting, ColdFire loop differences, and constructor/destructor ordering are the fragile areas; bad linker symbols can clear the wrong memory.

## Test/Build Signals
Build signal is `crt0.o`; runtime signal is reaching `main` with zero argc and clean termination through `exit`.
