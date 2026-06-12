# Research: sources/newlib-cygwin/libgloss/mep/syscalls.S

## Purpose
MeP simulator syscall veneer layer.

## Important APIs/Data Structures
Macro `S(n)` defines weak syscall functions. Exports wrappers for `open`, `close`, `__mep_read`, `__mep_write`, `lseek`, `unlink`, `getpid`, `kill`, `fstat`, argv helpers, and other host services. `sysret` bridges return values and errno.

## Control Flow
Each wrapper emits a compact syscall instruction encoding based on `SYS_*`, then branches to `sysret`. `sysret` saves return registers, calls `__errno`, stores the syscall errno value, restores the link register, and returns the syscall result.

## Dependencies
Depends on `syscall.h` numeric constants and newlib `__errno`.

## Integration Points
Used by MeP C wrappers such as `read.c` and `write.c` and by libc direct syscalls.

## Risks
Wrapper names and `SYS_` aliases must stay synchronized. Always writing errno may overwrite it even for successful calls if the simulator returns nonzero errno conventions unexpectedly.

## Test/Build Signals
Simulator file and argv calls should link and set errno correctly on failures.
