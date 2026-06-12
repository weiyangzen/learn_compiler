# Research: sources/newlib-cygwin/libgloss/rs6000/simulator.S

## Purpose
PowerPC simulator syscall veneer collection for basic hosted operations.

## Important APIs/Data Structures
Exports wrappers such as `_exit`, `access`, `brk`, `close`, `dup`, `gettimeofday`, `lseek`, `open`, `read`, `write`. Each wrapper loads a host syscall number into `r0` and executes `sc`.

## Control Flow
The wrapper places the syscall number in `r0`, executes `sc`, returns on non-error condition, or branches to `_cerror` to set errno. `_exit` traps in a loop after the exit syscall.

## Dependencies
Depends on `ppc-asm.h`, simulator `sc` handling, and `_cerror` from the simulator C support.

## Integration Points
Built into `libsim.a` for RS/6000 simulator specs.

## Risks
Syscall numbers and condition handling are simulator ABI-specific; wrong mappings affect all hosted I/O.

## Test/Build Signals
Simulator tests for read/write/open/close/brk/lseek and exit validate this file.
