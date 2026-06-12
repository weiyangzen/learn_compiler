# Research: sources/newlib-cygwin/libgloss/rx/exit.S

## Purpose
This file implements RX process termination with finalization support before delegating to the monitor exit syscall.

## Important APIs/Data Structures
It exports `__exit`; through `SYSCALL(SYS_exit)` it performs the exit trap body after finalization. It calls `__rx_fini` before the syscall and preserves `r1-r2` around that call.

## Control Flow
`__exit` saves the exit arguments, branches to `__rx_fini` to run fini-array/destructor logic, restores the saved registers, loads `SYS_exit` into `r5`, executes `int #255`, and returns if the monitor unexpectedly returns.

## Dependencies
It includes `rxsys.h` for `SYSCALL` and `SYS_exit` and depends on `crt0.S`/`crtn.S` for `__rx_fini`.

## Integration Points
C library `exit` and startup fall-through paths use this low-level terminal routine. It is the point where RX destructor support meets the semihosting exit ABI.

## Risks
If `__rx_fini` is missing or malformed, termination may fail before reaching the monitor. If the monitor returns from exit, the wrapper has no infinite-loop fallback.

## Test/Build Signals
Build signals include resolving `__rx_fini` and `SYS_exit`. Runtime tests should verify destructors run and the simulator observes the expected exit status.
