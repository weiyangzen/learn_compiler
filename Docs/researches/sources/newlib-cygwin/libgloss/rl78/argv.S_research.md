# Research: sources/newlib-cygwin/libgloss/rl78/argv.S

## Purpose
RL78 simulator syscall veneer that requests simulator-provided argument vector data.

## Important APIs/Data Structures
Exports `__argv` and uses `SYS_argv` through macros from `rl78-sys.h`.

## Control Flow
The veneer expands a syscall macro, enters the simulator breakpoint/trap path, and returns the simulator result or fixed macro-defined status to the caller.

## Dependencies
Depends on `rl78-sys.h`, `syscall.h`, and the RL78 simulator recognizing the syscall trap ABI.

## Integration Points
Built into RL78 `libsim.a` as the low-level libc hook for this operation.

## Risks
The wrapper is only as complete as the simulator service. Argument layout must match the simulator ABI exactly.

## Test/Build Signals
Assembly success plus a simulator smoke test that invokes `__argv` validates this veneer.
