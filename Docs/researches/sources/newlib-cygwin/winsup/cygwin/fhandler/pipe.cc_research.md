# Research: sources/newlib-cygwin/winsup/cygwin/fhandler/pipe.cc

## Purpose

This file implements Cygwin pipe file handlers. It maps POSIX pipe behavior onto Windows named pipe handles, including blocking and nonblocking I/O, fork/exec inheritance behavior, `/proc/<pid>/fd` naming, `select` wakeups, `fstat`, `ioctl(FIONREAD)`, and pipe creation.

The implementation covers both `fhandler_pipe`, which owns anonymous pipe endpoints used by Cygwin, and shared `fhandler_pipe_fifo` write behavior used by pipes and FIFOs. It deliberately avoids using simple `CreatePipe` for the main Cygwin pipe path because the Windows handles need specific access rights for status queries, nonblocking emulation, and signal-aware waits.

## Important APIs and Data Structures

- `fhandler_pipe_fifo::fhandler_pipe_fifo()` initializes common pipe/FIFO state: `status`, `pipe_buf_size`, and `pipe_mtx`.
- `fhandler_pipe::fhandler_pipe()` marks the handler as needing fork fixup and tracks `popen_pid`.
- `fhandler_pipe::set_pipe_non_blocking(bool)` calls `NtSetInformationFile(FilePipeInformation)` to set byte-stream read mode and completion mode.
- `fhandler_pipe::init(HANDLE, DWORD, mode_t, int64_t)` initializes the base handler, close-on-exec mode, inode, and unique endpoint id.
- `fhandler_pipe::open(int, mode_t)` reopens a pipe through `/proc/<pid>/fd/pipe:[id]`, duplicating a matching read or write endpoint from the current or target process.
- `fhandler_pipe::raw_read(void *, size_t&)` implements signal-aware, mutex-protected pipe reads.
- `fhandler_pipe_fifo::raw_write(const void *, size_t)` implements POSIX-style write semantics, including atomicity around `PIPE_BUF`, nonblocking `EAGAIN`, `SIGPIPE`, and short writes.
- `fhandler_pipe::create(...)` has two creation paths: a public `CreateNamedPipe`/`CreateFile` helper and the primary `NtCreateNamedPipeFile`/`NtOpenFile` helper used to build two `fhandler_pipe` endpoints.
- `pipe_mtx` serializes endpoint I/O. `select_sem` coordinates select/read/write wakeups. `pipe_buf_size` stores inbound quota, with a `PIPE_BUF` fallback for native programs that create zero-sized pipes.
- `STATUS_PIPE_IS_CLOSED(status)` normalizes several NT statuses to the POSIX closed-pipe case for writes.

## Control Flow

Open-by-proc-fd starts by parsing `/proc/<pid>/fd/pipe:[uniq_id]`. For the current process, it scans the Cygwin fd table for an endpoint with a matching unique id and compatible read/write access, then duplicates the local handler. For another process, it opens the process for `PROCESS_DUP_HANDLE`, asks `pinfo` for serialized pipe fhandler data, and duplicates the remote Windows handle into the current process.

Read flow first waits on `pipe_mtx`, respecting nonblocking mode, signals, and cancellation. It then repeatedly queries `FilePipeLocalInformation` to decide whether data is available, EOF was reached, or a wait on `select_sem` is needed. When Windows-level nonblocking is necessary, it temporarily changes pipe completion mode around `NtReadFile`, then restores blocking mode.

Write flow is also mutex-protected when a pipe mutex exists. It estimates available pipe space from the configured buffer size and `FilePipeLocalInformation`, uses temporary real nonblocking mode when required, and performs `NtWriteFile` through an event so pending writes can be interrupted or cancelled. It handles POSIX atomic write requirements by writing all-or-nothing for requests up to `PIPE_BUF`, and by probing available capacity for larger writes to return useful short writes.

Pipe creation builds installation-key-scoped named pipe names with process and per-process unique ids. The main `fhandler_pipe::create(fhandler_pipe *[2], ...)` path calls `nt_create`, constructs read and write fhandlers, creates endpoint mutexes derived from the NT pipe object name, and shares a `select_sem` between both endpoints.

## Dependencies

This file depends heavily on Windows NT APIs and Cygwin runtime internals:

- NT APIs: `NtCreateNamedPipeFile`, `NtOpenFile`, `NtReadFile`, `NtWriteFile`, `NtSetInformationFile`, `NtQueryInformationFile`, `NtQueryObject`, `NtClose`.
- Win32 APIs: `CreateNamedPipe`, `CreateFile`, `DuplicateHandle`, `CreateMutex`, `CreateSemaphore`, `CreateEvent`, `CancelIo`, `CloseHandle`, `PeekNamedPipe`.
- Cygwin runtime classes and helpers: `fhandler_base`, `build_fh_dev`, `path_conv`, `pinfo`, `cygheap_fdenum`, `cygheap_fdget`, `cygwait`, `pipe_data_available`, `fork_fixup`, `sec_none_cloexec`, `__seterrno_from_nt_status`, and debug/syscall logging helpers.
- Signal/cancellation integration uses `raise(SIGPIPE)`, `pthread::static_cancel_self()`, `WAIT_SIGNALED`, and `WAIT_CANCELED`.

## Integration Points

- `/proc/<pid>/fd` integration uses `get_proc_fd_name()` and the special `pipe:[ino]` string understood by `fhandler_pipe::open`.
- `select` integration relies on `select_sem`, `release_select_sem`, and external pipe readiness helpers.
- Fork and exec integration is handled by `set_close_on_exec`, `fixup_after_fork`, and `dup`, all of which must keep the base handle, mutex, and semaphore inheritance in sync.
- Standard descriptor import from non-Cygwin parents uses `set_pipe_buf_size()` to infer quota from inherited handles.
- Generic filesystem behavior is intentionally limited: `lseek`, `fadvise`, `fallocate`, and `fstatvfs` return pipe-appropriate errors, while `fstat` reports `FH_PIPE` and stable pipe inode information.

## Risks

- Nonblocking behavior is delicate because Windows pipe completion mode is temporarily changed and then restored; failure paths must not leave `real_non_blocking_mode` set or the handle in the wrong mode.
- Mutex release is spread across normal and error paths. Missing a `ReleaseMutex` would deadlock future I/O on the endpoint.
- `select_sem` release counts are derived from object handle counts; incorrect accounting could cause missed wakeups or spurious readiness.
- Open-by-`/proc` can only duplicate a pipe endpoint with compatible access rights. Error selection between `ENOENT` and `EACCES` is observable behavior.
- Pipe naming and unique ids assume installation key, process id, and incrementing ids are enough to avoid collisions and support `/proc` naming.
- The code translates many NT pipe statuses into POSIX errors. Changes to status handling can alter EOF, `EAGAIN`, `EPIPE`, or `EINTR` behavior.

## Test and Build Signals

- Build coverage should compile this file with the Cygwin fhandler classes, NT declarations, and pipe device definitions available.
- Runtime tests should cover `pipe`, `pipe2(O_CLOEXEC)`, fork/exec inheritance, `dup`, close-on-exec, nonblocking read/write, `select`/poll readiness, signal interruption, cancellation, and `SIGPIPE`.
- Behavioral tests should check `/proc/self/fd/<n>` and `/proc/<pid>/fd/pipe:[id]` reopening for read and write endpoints, including access-mismatch failures.
- Large write tests should verify atomicity for writes up to `PIPE_BUF`, short writes above `PIPE_BUF`, and `EAGAIN` when no bytes can be written in nonblocking mode.
- Interop tests with native Windows-created pipes are relevant because this file has explicit fallback logic for inherited non-Cygwin pipes and zero-sized pipe buffers.
