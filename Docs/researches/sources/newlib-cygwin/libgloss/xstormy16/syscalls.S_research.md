# Research: sources/newlib-cygwin/libgloss/xstormy16/syscalls.S

## Purpose

This assembly file implements Xstormy16 simulator syscall wrappers.

## Important APIs/Data Structures

- Exports `_exit`, `_open`, `_close`, `_read`, `_write`, `_lseek`, `_unlink`, `_getpid`, `_kill`, `_fstat`, `_chdir`, `_stat`, `_chmod`, `_utime`, `_time`, `_gettimeofday`, `_times`, and `_link`.
- Loads `SYS_*` into `r1` and executes `.hword 0x0001` as the simulator syscall instruction.
- `syscall_error` writes the monitor error from `r0` into `errno` via `__errno` while preserving return value `r2`.

## Control Flow

Each wrapper follows the same sequence: set syscall number, trap to the simulator, branch to error handling if `r1` is nonzero, otherwise return. The error path stores errno and returns the syscall result.

## Dependencies

It depends on `<syscall.h>` for numeric syscall identifiers and on newlib's `__errno` helper.

## Integration Points

`Makefile.inc` includes it in the Xstormy16 `libsim.a` archive.

## Risks

The register convention is global for all wrappers; if the simulator changes success/error registers, every call breaks. The hand-written file must remain in sync with `syscalls.m4`.

## Test/Build Signals

Runtime tests should exercise one successful and one failing simulator syscall and confirm errno preservation.
