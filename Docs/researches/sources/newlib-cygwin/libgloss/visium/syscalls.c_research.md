# Research: sources/newlib-cygwin/libgloss/visium/syscalls.c

## Purpose

This file implements Visium hosted syscalls for debug and simulator targets, including file I/O, time, process exit, and command-line/clock simulator helpers.

## Important APIs/Data Structures

- Core helper: `do_syscall(action, p1, p2, p3, p4, &error)`.
- Simulator backend: `struct file_register2` at `_sim_fileio_register` when `TARGET_SIM` is defined.
- Debug backend: inline assembly writes the action to address `0x20002208` and reads return/error registers.
- Public APIs: `close`, `_exit`, `fstat`, `gettimeofday`, `isatty`, `lseek`, `open`, `read`, `rename`, `stat`, `system`, `unlink`, `write`, plus simulator-only `_get_cmdline` and `clock`.

## Control Flow

Each public API marshals arguments into `do_syscall`, then translates negative status or special failure returns into local `errno` using `__hosted_from_gdb_errno`. `open`, `rename`, `stat`, `system`, and `unlink` include NUL-terminated path/string lengths. `fstat`, `stat`, and `gettimeofday` translate GDB protocol structs back into native structures.

## Dependencies

It depends on `io.h` for conversion helpers and protocol structs, `syscall.h` for action numbers, standard POSIX headers, and either simulator symbols or the Visium software-interrupt register.

## Integration Points

`sim-syscalls.c` includes this file with `TARGET_SIM`; `Makefile.inc` also compiles it directly into `libdebug.a` for debug-hosted operation.

## Risks

Pointer arguments are cast to `unsigned`, so the ABI assumes target pointers fit in that type. The debug path embeds a fixed software-interrupt address. Timezone support is stubbed as GMT/no DST.

## Test/Build Signals

Build signals are clean compilation in both direct and `TARGET_SIM` modes. Runtime tests should cover open/read/write/stat/error paths in simulator and debug configurations.
