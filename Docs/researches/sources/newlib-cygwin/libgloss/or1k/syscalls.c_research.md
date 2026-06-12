# Research: sources/newlib-cygwin/libgloss/or1k/syscalls.c

## Purpose
Provides OR1K newlib reentrant syscall stubs, with real output support through `_write_r`.

## Important APIs/Data Structures
Exports `_write_r`, `_exit`, and stubs for `_close_r`, `_execve_r`, `_fork_r`, `_fstat_r`, `_getpid_r`, `_gettimeofday`, `_isatty_r`, `_kill_r`, `_link_r`, `_lseek_r`, `_open_r`, `_read_r`, `_readlink_r`, `_stat_r`, and `_unlink_r`.

## Control Flow
`_write_r` emits each byte via `_or1k_outbyte` and inserts `\r` before `\n`. `_exit` calls `_or1k_board_exit` and then loops. Other syscalls set `_errno` or `errno` to `ENOSYS` or `EIO` and fail, with `_isatty_r` returning 0.

## Dependencies
Depends on newlib reentrancy headers, `board.h`, and `_or1k_outbyte` from output support.

## Integration Points
Connects libc I/O and process/filesystem requests to minimal bare-metal OR1K behavior.

## Risks
Many syscalls are stubs, so filesystem/process/time support is absent. A few functions set global `errno` instead of `reent->_errno`, which may be inconsistent in reentrant contexts.

## Test/Build Signals
Runtime tests should verify stdout output CRLF translation and that unsupported syscalls return documented errors. Link tests should ensure newlib references resolve.
