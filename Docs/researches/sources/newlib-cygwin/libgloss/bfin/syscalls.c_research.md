# Research: sources/newlib-cygwin/libgloss/bfin/syscalls.c

## Purpose

`bfin/syscalls.c` implements the Blackfin simulator/libgloss syscall layer used by newlib. It maps newlib reentrant syscall entry points such as `_read`, `_write`, `_open`, `_close`, `_sbrk`, and `_gettimeofday` onto a Blackfin `excpt 0` trap ABI and provides startup argument setup before calling `main`.

## Important APIs/Data Structures

- `do_syscall(int reason, void *arg)` is the central inline trap wrapper. It executes `excpt 0`, passes the syscall reason and argument block in registers, captures result registers and an error code, stores `errno`, and returns the primary result.
- `_read`, `_lseek`, `_write`, `_open`, `_kill`, `_fstat`, `_stat`, and `_link` build small integer argument blocks and call `do_syscall`.
- `_close`, `_exit`, `_getpid`, and `_unlink` pass a single pointer or cast pointer directly to `do_syscall`.
- `_sbrk` manages a simple heap using linker symbol `end`, static `heap_end`, and the live stack pointer bound to register `SP`.
- `_gettimeofday` returns seconds from `SYS_time` and always sets microseconds to zero.
- `_times`, `_isatty`, `_system`, `_rename`, and `_raise` are local stubs or minimal implementations.
- `__setup_argv_for_main(int argc)` and `__setup_argv_and_call_main()` query argument counts/strings through syscall reasons and call `main(argc, argv, NULL)`.

## Control Flow

Most syscall functions allocate a stack-local `int block[]`, fill it with scalar or pointer arguments cast to `int`, and dispatch to `do_syscall`. `_sbrk` initializes `heap_end` to linker symbol `end`, checks the requested increment against `stack_ptr`, returns `ENOMEM` on collision, otherwise advances the heap. `_exit` traps then marks control unreachable. Startup calls `SYS_argc`; if no arguments are available it calls `main` with `NULL` argv, otherwise it allocates argv and each string with `__builtin_alloca`, queries lengths with `SYS_argnlen`, fills strings with `SYS_argn`, and calls `main`.

## Dependencies

The file depends on newlib headers for types, `errno`, `struct stat`, `struct timeval`, `struct tms`, and syscall naming. It depends on local `"syscall.h"` for `SYS_*` reason numbers, on the Blackfin compiler's inline assembly constraints and `SP` register binding, on linker symbol `end`, and on an external trap handler or simulator implementing the `excpt 0` syscall ABI.

## Integration Points

Newlib calls these underscore-prefixed functions to satisfy POSIX-like operations on Blackfin simulator targets. CRT/startup code can call `__setup_argv_and_call_main` to bridge simulator-provided arguments into the user `main`. The heap implementation integrates with malloc through `_sbrk`, and file/time/process calls integrate with the trap host through `SYS_*` commands.

## Risks

Pointer arguments are cast through `int`, so this code assumes a Blackfin ABI where pointers fit in `int`. `do_syscall` sets `errno` unconditionally from the trap's error register, so the host ABI must return meaningful error codes. `_isatty` always returns true, `_times` always fails, `_system` and `_rename` return `ENOSYS`, and `_raise` is a no-op, which may surprise tests expecting fuller POSIX behavior. `_sbrk` only checks heap growth against the current stack pointer and has no synchronization.

## Test/Build Signals

Build signals require a Blackfin-capable compiler accepting the inline assembly constraints and register variable. Runtime validation needs the simulator/trap ABI: exercise read/write/open/close/stat/lseek/link/unlink, confirm `errno` propagation, allocate until `_sbrk` reports `ENOMEM`, verify `gettimeofday` seconds from `SYS_time`, and confirm argument setup passes simulator argv strings to `main`.
