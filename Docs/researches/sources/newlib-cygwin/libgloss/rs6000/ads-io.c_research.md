# Research: sources/newlib-cygwin/libgloss/rs6000/ads-io.c

## Purpose
Implements ADS board console I/O support for the RS/6000/PowerPC libgloss board or simulator runtime.

## Important APIs/Data Structures
Important entry points include `outbyte`, `print`, `read`, `write`. The central interface is memory-mapped or monitor-backed `inbyte`, `outbyte`, `read`, `write`, and `print`.

## Control Flow
Calls enter from libc hooks or diagnostic helpers, perform the board/simulator-specific monitor, mailbox, MMIO, or syscall operation, translate basic results, and return to the caller.

## Dependencies
Depends on the selected BSP, `ppc-asm.h` for assembly files, and common libgloss objects such as open/close/lseek/sbrk/read/write where listed by the makefile.

## Integration Points
Included in one of the RS/6000 BSP archives (`libsim.a`, `libmvme.a`, `libads.a`, `libmbx.a`, or related board libraries).

## Risks
The implementation is environment-specific; using it with the wrong board monitor or simulator can hang, trap, or silently lose I/O.

## Test/Build Signals
The matching board test executable linking and exercising console/exit/heap behavior is the useful signal.
