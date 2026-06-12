# Research: sources/newlib-cygwin/libgloss/hp74x/pa_stub.c

## Purpose
Implements the HP PA-RISC GDB remote protocol stub, register packet handling, memory read/write, trap mapping, and continue/step command loop. HP PA-RISC HP 9000/74x libgloss board-support and monitor-debugger code for booting, console I/O, exception vectors, and GDB remote-stub behavior.

## Important APIs/Data Structures
Primary functions/entry labels: `hex`, `getpacket`, `putpacket`, `mem2hex`, `hex2mem`, `set_debug_traps`, `computeSignal`, `hexToInt`, `flush_i_cache`, `x1`. Local macros/constants: `OPT_PDC_CACHE`, `OPT_PDC_ADD_VALID`, `PGZ_MEM_PDC`, `CALL_PDC`, `RADDR_ALIGN`, `BUFMAX`, `NUMGPRS`, `NUMSRS`, `NUMCRS`, `NUMSPCLS`, `NUMFPRS`, `NUMGPRBYTES`, `NUMSRBYTES`, `NUMCRBYTES`, `NUMSPCLBYTES`, `NUMFPRBYTES`. Includes: `signal.h`, `hppa-defs.h`.

## Control Flow
Exception entry calls `handle_exception`, maps the PA trap to a signal, sends a GDB remote packet, loops over packets, services register/memory commands, and returns a mode value for continue or single-step after flushing the instruction cache.

## Dependencies
Local HP PA-RISC monitor contracts dominate: PDC/IODC calls, `hppa-defs.h`, IVA/vector setup, linker symbols, and HP tool commands in the makefile. Direct includes in this file are `signal.h`, `hppa-defs.h`.

## Integration Points
Integrated by the hp74x makefile into `crt0.o`, `hppa.o`, boot/test images, and the remote debugger path used by PA-RISC target firmware.

## Risks
Syscall numbers, register conventions, and trap return/errno conventions must match the simulator or monitor exactly. Debugger protocol and exception-vector code directly touches target memory/register state; packet parsing or vector mistakes can make debugging impossible.

## Test/Build Signals
The hp74x makefile has `test`, `checksum`, and `boot` targets that link `test`, produce a raw image, and manipulate an HP LIF volume.
