# Research: sources/newlib-cygwin/libgloss/moxie/crt0.S

## Purpose
This moxie startup fragment initializes target runtime state before C code runs.

## Important APIs/Data Structures
Important symbols: `__start`, `_start`, `.Lend`. Macros/constants: none visible in this file. Weak symbols: `_start`.

## Control Flow
The entry labels set stack and frame pointer, zero BSS with `memset`, call `_init`, register `_fini` with `atexit`, load simulator-provided `argc`/`argv`, then call `main` and `exit`.

## Dependencies
It depends on `_stack`, `__bss_start__`, `__bss_end__`, `memset`, `_init`, `_fini`, `atexit`, `main`, and `exit`.

## Integration Points
It is assembled into the moxie libgloss startup/syscall support selected by the architecture build rules.

## Risks
Because this is ABI-level assembly, register conventions, stack layout, linker symbols, and simulator instruction semantics must match the target exactly.

## Test/Build Signals
No standalone unit test is present in this file. Build validation should confirm that Moxie `Makefile.inc` places related objects in `libsim.a` or `libqemu.a`, and runtime validation should exercise the exported symbol under the matching simulator/monitor.
