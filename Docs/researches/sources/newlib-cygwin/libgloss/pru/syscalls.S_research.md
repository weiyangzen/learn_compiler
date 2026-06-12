# Research: sources/newlib-cygwin/libgloss/pru/syscalls.S

## Purpose
Defines PRU low-level syscall veneers that communicate with the simulator/debug environment using the PRU syscall ABI.

## Important APIs/Data Structures
Exports syscall wrapper symbols such as `__SC_ret`, `__SC_ret_skip_errno_set`, `_open` and shared return helper `__SC_ret`. It includes `syscall.h` for syscall numbers and references `_impure_ptr` for errno/reentrancy state.

## Control Flow
Each veneer loads a syscall number, performs the target trap/call sequence, normalizes the return through `__SC_ret`, and records errors where required by newlib.

## Dependencies
Depends on PRU assembler syntax, `syscall.h`, simulator/debugger syscall handling, and newlib reentrancy layout.

## Integration Points
This file is part of PRU `libgloss.a` and underpins `_read`, `_write`, `_open`, and related libc hooks used by higher-level helpers.

## Risks
The ABI differs across PRU cores/simulators; register preservation or errno mistakes will affect every syscall wrapper.

## Test/Build Signals
Assembler success plus libc I/O/open/close tests under the PRU simulator are the key signals.
