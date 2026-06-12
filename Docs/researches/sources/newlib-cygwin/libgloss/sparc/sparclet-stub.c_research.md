# Research: sources/newlib-cygwin/libgloss/sparc/sparclet-stub.c

## Purpose
This file implements a SPARClet GDB remote debugging stub with SPARClet-specific debug/cache/ASR register support. It speaks the GDB remote serial protocol over `getDebugChar`/`putDebugChar` and controls target execution through traps.

## Important APIs/Data Structures
Important data includes `BUFMAX`, `NUMREGS 121`, `NUMREGBYTES`, `enum regnames`, packet buffers, `initialized`, `mem_err`, and the hard-trap-to-signal table. Key APIs are `set_debug_traps`, `breakpoint`, and the internal packet/memory/register helpers. It also includes SPARClet special windows, cache/debug registers, and single-register packet support.

## Control Flow
The low-level assembly trap entry spills register windows, switches to a trap stack, saves register state, enables controlled trap handling, and calls C `handle_exception`. The C layer sends stop replies, parses packets such as register read/write, memory read/write, continue, step, and kill, patches breakpoints as needed, and resumes by updating saved PC/NPC.

## Dependencies
It depends on SPARC trap/register-window behavior, `signal.h`, `string.h`, serial character routines from the standalone library, trap-vector installation helpers, and target cache flushing after code patches.

## Integration Points
The startup and standalone support libraries install these traps when debugging is enabled. GDB uses this file's packet engine as the remote target endpoint.

## Risks
Trap assembly and saved-register layout must match the CPU variant exactly. Memory probing intentionally catches faults, but bad trap setup can recursively fault. Packet buffers are fixed-size, and hardware-breakpoint support is variant-specific.

## Test/Build Signals
Build signals are successful compilation with the matching CPU headers and support library. Runtime validation should cover GDB connect, `g`/`G`, memory read/write, breakpoints, single-step, continue, kill, and fault recovery.
