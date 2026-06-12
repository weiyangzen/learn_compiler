# Research: sources/newlib-cygwin/libgloss/crx/crt0.S

## Purpose
Provides the crx program entry code. It establishes the initial runtime state, clears or prepares memory as required, calls initialization hooks, transfers control to `main`, and routes the return value to the architecture exit path. The file is 93 lines and belongs to the `crx` libgloss area.

## Important APIs/data structures
- Assembly/linker-visible labels: `_start`, `_main`, `_atexit`, `_exit`, `__dispatch_table`.
- Defines `_dispatch_table`, a fixed dispatch-vector array populated with CRX exception handlers.

## Control flow
- Startup begins at `_start` or `__start`, performs architecture-specific register/stack/BSS setup, then calls C initialization and `main` before falling into `exit` or `_exit`.
- Exception dispatch tables and handlers provide default routing for architecture traps, generally delegating back to a host-service trap or looping in a default handler.

## Dependencies
- Runtime/link dependencies: newlib/libc `atexit`, user program `main`, C runtime `_init`, C runtime `_fini`.

## Integration points
- Integrated as the first runtime object on the link line; libc and user code depend on it to enter `main` with initialized runtime state.

## Risks
- Startup code is tightly coupled to linker symbols, stack layout, and ABI register conventions, so small instruction-order changes can prevent any program from starting.

## Test/build signals
- Startup validation is a linked hello-world or constructor/destructor program that reaches `main`, initializes BSS/data, and exits with the expected status.

## File-Specific Notes
- Notable implementation tokens are `atexit`, `main`, `_init`, `_fini`.
- Source comments identify the component as: # crt0.S -- CRX default start-up routine                                     # .globl		__dispatch_table
