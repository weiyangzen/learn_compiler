# Research: sources/newlib-cygwin/libgloss/cris/crt0.S

## Purpose
Provides the cris program entry code. It establishes the initial runtime state, clears or prepares memory as required, calls initialization hooks, transfers control to `main`, and routes the return value to the architecture exit path. The file is 92 lines and belongs to the `cris` libgloss area.

## Important APIs/data structures
- Assembly/linker-visible labels: `__start`.
- Included interfaces: `"newlib.h"`, `"irqtable.S"`.
- Important macros/constants: `L`, `L`, `_init`, `_fini`, `IN_CRT0`.

## Control flow
- Startup begins at `_start` or `__start`, performs architecture-specific register/stack/BSS setup, then calls C initialization and `main` before falling into `exit` or `_exit`.

## Dependencies
- Direct includes are `"newlib.h"`, `"irqtable.S"`.
- Runtime/link dependencies: newlib/libc `atexit`, user program `main`, C runtime `_init`, C runtime `_fini`.

## Integration points
- Integrated as the first runtime object on the link line; libc and user code depend on it to enter `main` with initialized runtime state.

## Risks
- Startup code is tightly coupled to linker symbols, stack layout, and ABI register conventions, so small instruction-order changes can prevent any program from starting.

## Test/build signals
- Startup validation is a linked hello-world or constructor/destructor program that reaches `main`, initializes BSS/data, and exits with the expected status.

## File-Specific Notes
- Notable implementation tokens are `atexit`, `main`, `_init`, `_fini`, `__libc_init_array`, `__libc_fini_array`.
- Source comments identify the component as: ; Rudimentary v0..v32-compatible startup stub. .section .startup,"ax"
