# Research: sources/newlib-cygwin/libgloss/xtensa/crt1-sim.S

## Purpose

This Xtensa simulator startup file sets up C state, obtains argv from simulator syscalls, clears BSS through simulator memset, and runs `main`.

## Important APIs/Data Structures

- Exported `_start`.
- Initializes interrupt/window/vector state and stack.
- Suspends nonzero cores using `waiti`.
- Uses `SYS_argv_size`, `SYS_argv`, `SYS_argc`, and `SYS_memset` via `simcall`.
- Calls `__clibrary_init`, `main`, and `exit`.

## Control Flow

After common Xtensa setup, core 0 reserves aligned stack space for argv, enables PS and coprocessors, clears BSS using simulator calls, asks the simulator to write argv to the stack and return argc, initializes the C library, then calls `main(argc, argv, envp)`.

## Dependencies

It depends on `xtensa/config/core-isa.h`, `xtensa/corebits.h`, `syscalls.h`, linker symbols, `simcall`, and C runtime symbols.

## Integration Points

`Makefile.inc` installs `crt1-sim.o` for simulator ELF specs.

## Risks

The startup path assumes QEMU/simulator semihosting calls for argv and memset. Non-core0 CPUs are permanently suspended.

## Test/Build Signals

Runtime validation should check argv propagation, BSS zeroing, single-core behavior, constructor/destructor calls, and exit status.
