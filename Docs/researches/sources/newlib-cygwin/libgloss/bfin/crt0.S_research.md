# Research: sources/newlib-cygwin/libgloss/bfin/crt0.S

## Purpose
This is a compact Blackfin startup file that performs basic C runtime setup before calling the newlib argument setup/main helper.

## Important APIs/Data Structures
It exports `__start`. It references linker symbols `__edata`, `__end`, `__ROFIXUP_END__` for FDPIC, and runtime symbols `__init`, `_atexit`, `__fini`, `___setup_argv_and_call_main`, and `_exit`.

## Control Flow
`__start` creates a small stack frame with `link 0xc`, clears `.bss` from `__edata` to `__end` byte by byte, optionally initializes the FDPIC GOT pointer from `__ROFIXUP_END__`, calls `__init`, registers `__fini` with `_atexit`, calls `___setup_argv_and_call_main`, then jumps to `_exit`.

## Dependencies
It depends on Blackfin assembly syntax, linker-provided data-section symbols, and libc/newlib initialization helpers. FDPIC builds require GOT/fixup symbols.

## Integration Points
`Makefile.inc` includes this in libgloss startup objects. It is a simpler alternative to `basiccrt.S` for configurations where board-level vector, stack, and clock setup are not needed.

## Risks
The bytewise BSS clear is simple but may be slow. Stack setup is minimal compared with `basiccrt.S`, so it assumes an execution environment has already provided enough runtime state. FDPIC handling must match linker output.

## Test/Build Signals
Assembly/link tests should confirm `__start` resolves all init/fini and argv helper symbols. Runtime checks should verify BSS clearing, constructor/destructor behavior, and handoff to `main` through `___setup_argv_and_call_main`.
