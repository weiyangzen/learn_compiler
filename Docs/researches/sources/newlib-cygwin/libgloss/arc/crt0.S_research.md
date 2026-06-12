# Research: sources/newlib-cygwin/libgloss/arc/crt0.S

## Purpose

`crt0.S` is the ARC startup routine for bare-metal programs. It initializes architectural state, clears BSS, invokes constructors, optionally starts profiling, calls the main helper, and exits.

## Important APIs and Data Structures

Key symbols are `__start`, weak `__setup_argv_and_call_main`, `_exit_halt`, and the interrupt vector table entries for ARC EM/HS. It uses linker symbols through `arc-symbols.h` and external functions `_init`, `_fini`, `atexit`, `main`, `exit`, `_monstartup`, and `_mcleanup`.

## Control Flow

Execution begins at `__start`, sets GP and SP, enables selected architecture features, clears small-data BSS, zeroes registers, calls `_init`, registers `_fini`, optionally initializes profiling, calls `__setup_argv_and_call_main`, optionally writes profiling cleanup, then jumps to `exit`. `_exit_halt` issues `flag 1` and loops.

## Dependencies

It depends on ARC ISA variants, linker-defined memory symbols, `arc-symbols.h`, and the C runtime functions linked from libc/libgloss.

## Integration Points

This startup object is installed for ARC specs and can be paired with `arc-main-helper.o` to obtain backend-provided argc/argv.

## Risks

Architecture conditionals are dense: ARC601, ARC600/700, EM/HS, code-density, barrel shifter, and RF16 variants must all preserve valid startup semantics. Incorrect linker symbols can corrupt stack or BSS.

## Test and Build Signals

Build signals are successful assembly across ARC variants. Runtime signals include cleared BSS, valid stack/GP, constructors running, main called once, and halt/exit behavior after return.
