# Research: sources/newlib-cygwin/libgloss/arm/linux-crt0.c

## Purpose
This is the ARM Linux process startup shim for newlib/libgloss. It adapts the kernel-provided initial stack into a normal C `main(argc, argv, envp)` call and exits through libc `exit`.

## Important APIs/Data Structures
It defines `_start` directly, or an ARM-state `_start` trampoline plus `_start_thumb` when building Thumb without `PREFER_THUMB`. It declares `main(int, char **, char **)`, uses the global `environ`, and has a noreturn helper `_main`.

## Control Flow
At entry, `_start` treats the current stack pointer as an array whose first word is `argc` and whose following words are `argv`. `_main` sets `environ` to the word after the terminating `argv` NULL, calls `main(argc, argv, environ)`, and passes the return value to `exit`.

## Dependencies
It includes `<stdlib.h>`, `<unistd.h>`, and `arm.h`. It depends on the Linux ARM process ABI stack layout and on libc-provided `exit` and `environ`.

## Integration Points
This file belongs to the ARM Linux libgloss specs path, not the bare-metal semihosting path. Its `_start` symbol is the linker entry for Linux-hosted newlib programs.

## Risks
The naked function relies on compiler behavior not adding a prologue. Any ABI mismatch in initial stack layout breaks argument and environment setup. Thumb interworking depends on correct `arm.h` feature macros and linker placement of `_start_thumb`.

## Test/Build Signals
Build tests should assemble both ARM and Thumb variants. Runtime smoke tests should confirm `argc`, `argv`, `environ`, and `main` return-to-`exit` behavior under an ARM Linux execution environment.
