# Research: sources/newlib-cygwin/libgloss/m68k/mvme162lx-asm.S

## Purpose
MVME162LX monitor/debug stub assembly for M68K exception entry, register capture, frame chaining, and return from debugger-controlled exceptions.

## Important APIs/Data Structures
`return_to_super`, `return_to_user`, `_debug_level7`, `_catchException`, `_returnFromException`, `registers`, `lastFrame`, `superStack`, `exceptionSize`.

## Control Flow
Exception entry disables interrupts, saves integer and optional 68881 floating-point state into `registers`, copies the CPU exception frame into a linked frame record, calls the remote debugger handler, and later rebuilds the saved frame before `rte`.

## Dependencies
Depends on `asm.h` symbol macros, M68K/68020 frame formats, optional `__HAVE_68881__`, and C globals supplied by the MVME stub.

## Integration Points
Integrates below C code as the architecture-specific trap front end for `handle_exception` or `remcomHandler`; linker scripts and board startup must place the globals and vectors consistently.

## Risks
High risk around stack-frame word counts, supervisor/user stack selection, CPU-family conditionals, and FPU save/restore state; small offset errors corrupt exception return.

## Test/Build Signals
Build signal is successful assembly for the selected M68K CPU variant; runtime signal is debugger entry on exceptions and exact resume via `rte`.
