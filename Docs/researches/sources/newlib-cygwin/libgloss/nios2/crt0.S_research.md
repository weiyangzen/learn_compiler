# Research: sources/newlib-cygwin/libgloss/nios2/crt0.S

## Purpose
This nios2 startup fragment initializes target runtime state before C code runs.

## Important APIs/Data Structures
Important symbols: `__stack`, `__gp`, `__bss_start`, `__bss_end`, `__reset`, `__interrupt_handler`, `__start`. Macros/constants: `NIOS2_ICACHE_LINE_SIZE`, `NIOS2_ICACHE_SIZE`, `NIOS2_DCACHE_LINE_SIZE`, `NIOS2_DCACHE_SIZE`. Weak symbols: `exit`.

## Control Flow
The reset/start path initializes caches, stack pointer, global pointer, clears BSS, calls `__libc_init_array`, invokes `main(0, 0)`, and then calls `exit` if available or loops forever.

## Dependencies
It depends on Nios II cache instructions, `__stack`, `_gp`, `__bss_start`, `__bss_end`, `__libc_init_array`, `main`, and optional `exit`.

## Integration Points
It is assembled into the nios2 libgloss startup/syscall support selected by the architecture build rules.

## Risks
Because this is ABI-level assembly, register conventions, stack layout, linker symbols, and simulator instruction semantics must match the target exactly.

## Test/Build Signals
No standalone unit test is present in this file. Build validation should confirm that Nios II `Makefile.inc` builds this into hosted `libnios2.a` with `HOSTED=1` where applicable, and runtime validation should exercise the exported symbol under the matching simulator/monitor.
