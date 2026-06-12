# Research: sources/newlib-cygwin/libgloss/nios2/io-nios2.S

## Purpose
Provides the Nios II low-level semihosting trap entry used by hosted I/O wrappers.

## Important APIs/Data Structures
Exports `__io_hosted`. The ABI passes request code in `r4` and argument pointer or immediate value in `r5`.

## Control Flow
`__io_hosted` executes `break 1` so the debug/semihosting agent can inspect the normal C calling-convention registers, then returns with `ret` when the host request completes.

## Dependencies
Depends on the Nios II assembler, the target ABI, and external trap handling by GDB/QEMU or board debug support.

## Integration Points
All hosted Nios II wrappers call this symbol; the protocol is documented in `nios2-semi.txt` and constants are declared in `io.h`.

## Risks
The comment says csky although the instruction and file are Nios II oriented. Any change to register convention or break number breaks every hosted syscall.

## Test/Build Signals
Assembly build should verify the symbol is exported. Runtime validation requires a semihosting environment that catches `break 1` and returns expected parameter values.
