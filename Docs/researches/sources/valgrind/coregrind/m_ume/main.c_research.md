# Research: sources/valgrind/coregrind/m_ume/main.c

## Purpose

`m_ume/main.c` is the common user-mode `execve()` emulation dispatcher. It checks whether a target path can be executed, chooses the appropriate executable-format loader, runs it, and emulates shell fallback behavior for scripts without `#!` and other execution failures.

## Important APIs and Data Structures

- `ExeHandler` pairs a format matcher with a loader.
- `exe_handlers[]` contains ELF plus script handlers on Linux/Solaris/FreeBSD, or Mach-O plus script handlers on Darwin.
- `VG_(pre_exec_check)(exe_name, out_fd, allow_setuid)` opens the file, checks executable permissions and setuid policy, reads an initial buffer, and returns the matching handler index as a `SysRes`.
- `VG_(do_exec_inner)(exe, info)` performs kernel-like executable loading without shell fallback.
- `VG_(do_exec)(exe_name, info)` is the top-level exec emulation with shell-style follow-up.
- `is_hash_bang_file()` and `is_binary_file()` support fallback diagnostics.
- `do_exec_shell_followup()` maps loader errors to shell-like behavior and exit codes.

## Control Flow

`VG_(do_exec)()` clears any previous interpreter fields, calls `VG_(do_exec_inner)()`, and invokes fallback handling if loading fails. `VG_(do_exec_inner)()` calls `VG_(pre_exec_check)()`, receives a handler index, invokes that handler's loader with the opened fd, and closes the fd afterward.

`VG_(pre_exec_check)()` opens the file, validates execute permission through `VG_(check_executable)()`, reads up to 4096 bytes, and scans handler matchers in order. Successful checks either return the still-open fd through `out_fd` or close it when the caller did not request it.

If execution fails with `ENOEXEC`, `do_exec_shell_followup()` treats non-binary files as shell scripts without a hash-bang line, switches `info->interp_name` to `/bin/sh` or Android's `/system/bin/sh`, rewrites `argv[0]`, and loads the interpreter. Other errors are diagnosed like a shell: missing file uses exit code 127, while directories, permission errors, bad hash-bang interpreters, and other no-exec cases use exit code 126.

## Dependencies

The module depends on core syscall/file wrappers, `VG_(check_executable)()`, client options such as `VG_(clo_xml)`, memory allocation helpers, `ExeInfo` from `pub_core_ume.h`, and the format-specific loader declarations in `priv_ume.h`.

## Integration Points

This is the central router between high-level exec emulation and concrete ELF, Mach-O, and script loaders. It writes interpreter fields in `ExeInfo`, adjusts `argv[0]` for fallback/script execution, emits user-facing diagnostics, and enforces setuid/setgid/setcap execution policy before loaders map any client image.

## Risks

The handler order matters because scripts and native binaries are both detected from a short file prefix. `is_hash_bang_file()` and `is_binary_file()` open files without closing their fds in the shown implementation, so repeated fallback diagnostics are sensitive to descriptor leakage unless handled elsewhere. Binary detection is intentionally crude and only checks bytes over 127 in the first 80 bytes. Fallback paths call `VG_(exit)()` directly, so callers cannot recover from many exec errors.

## Test and Build Signals

Build signals include correct conditional handler selection for supported OS families. Runtime signals include successful native binary exec, hash-bang script exec, shell fallback for executable text files without `#!`, correct rejection/warning for setuid-like targets, shell-compatible exit codes 126/127, and no XML-breaking warning output when `VG_(clo_xml)` is active.
