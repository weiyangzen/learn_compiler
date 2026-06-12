# Research: sources/newlib-cygwin/libgloss/arc64/crt0.S

## Purpose

`arc64/crt0.S` is the ARC64 bare-metal startup routine.

## Important APIs and Data Structures

Key symbols are `__start`, weak `__setup_argv_and_call_main`, `_exit_halt`, and local argv data. It uses macros from `asm.h` and linker symbols through `../arc/arc-symbols.h`.

## Control Flow

`__start` sets the stack, enables unaligned access, clears BSS with `memset`, clears general and optional floating-point registers, runs `_init`, registers `_fini`, calls the main helper, and jumps to `exit`. The weak helper calls `main` with argc 1, argv[0] set to `baremetal`, and null envp. `_exit_halt` flags halt and loops.

## Dependencies

It depends on ARC64 assembler support, `asm.h`, ARC linker symbols, `memset`, `_init`, `_fini`, `atexit`, `main`, and `exit`.

## Integration Points

This startup object is installed by the ARC64 make fragment and can be overridden by `arc-main-helper.o` for host-provided arguments.

## Risks

BSS clearing relies on correct linker symbols and `memset` availability early in startup. The default argv is synthetic unless replaced by the helper object.

## Test and Build Signals

Build signals are successful assembly for ARC64 modes. Runtime signals include cleared BSS, initialized stack/registers, constructors/destructors, and correct handoff to `main`.
