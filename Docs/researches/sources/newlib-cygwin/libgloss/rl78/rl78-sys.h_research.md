# Research: sources/newlib-cygwin/libgloss/rl78/rl78-sys.h

## Purpose
Defines RL78 simulator syscall assembly macros used by the small `.S` syscall veneer files.

## Important APIs/Data Structures
Macros include `ERR`, `OK`, `RET`, `S`, `SYSCALL`, `SYS__exit`. Key macros are `syscall_body`, `do_syscall`, `syscall_returns`, `S`, `SYSCALL`, `ERR`, `OK`, and `RET`, all parameterized by `SYS_*` numbers from `syscall.h`.

## Control Flow
Generated veneers load/encode the syscall number, execute the simulator breakpoint/trap sequence, and either return the simulator result or a fixed success/error value depending on the macro used.

## Dependencies
Depends on RL78 assembler syntax and `syscall.h` syscall number definitions.

## Integration Points
Included by RL78 `.S` syscall files in `libsim.a`.

## Risks
A macro bug affects every generated veneer; the trap encoding is simulator-specific and not a real OS ABI.

## Test/Build Signals
Assembly of all RL78 syscall veneers and simulator file-I/O smoke tests validate this header.
