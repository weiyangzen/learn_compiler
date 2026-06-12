# Research: sources/newlib-cygwin/libgloss/microblaze/linux-crt0.S

## Purpose
Startup code for MicroBlaze Linux-style user programs.

## Important APIs/Data Structures
Exports `_start`, `__init`, and `__fini`.

## Control Flow
Receives process entry from Linux ABI, arranges arguments/stack as expected, invokes `main`, and exits through Linux syscall support.

## Dependencies
Depends on Linux MicroBlaze ABI, `main`, and syscall veneers.

## Integration Points
Pairs with `linux-syscalls.S` and wrapper C files for hosted Linux execution.

## Risks
Argument and stack ABI must match the kernel. It is not suitable for bare-metal CRT use.

## Test/Build Signals
Linux-targeted MicroBlaze executable should enter `main(argc, argv, envp)` and exit through syscall `exit`.
