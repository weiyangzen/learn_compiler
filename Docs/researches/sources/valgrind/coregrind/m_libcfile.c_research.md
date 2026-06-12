# Research: sources/valgrind/coregrind/m_libcfile.c

## Purpose

`m_libcfile.c` provides Valgrind core replacements for file, directory, path, temporary-file, and socket operations without depending on the host C library. It wraps kernel syscalls behind `VG_` APIs, normalizes platform differences, and keeps Valgrind-private file descriptors out of the client's descriptor range.

## Important APIs and Data Structures

- `VG_(safe_fd)`, `VG_(open)`, `VG_(fd_open)`, `VG_(close)`, `VG_(read)`, `VG_(write)`, `VG_(pipe)`, `VG_(lseek)`, `VG_(pread)`, `VG_(poll)`, `VG_(fcntl)`, `VG_(dup)`, and `VG_(dup2)` are low-level syscall-backed file APIs.
- `VG_(stat)`, `VG_(fstat)`, `VG_(lstat)`, `VG_(fsize)`, `VG_(getxattr)`, and `VG_(is_dir)` expose a portable `struct vg_stat` view by translating platform-specific `vki_stat`, `vki_stat64`, and Linux `statx` layouts.
- `VG_(resolve_filename)` and FreeBSD-only `VG_(resolve_filemode)` inspect descriptors through `/proc`, `fcntl(F_GETPATH)`, or `sysctl(kern.proc.filedesc)`.
- `VG_(record_startup_wd)` and `VG_(get_startup_wd)` store the startup working directory, using `getcwd` on most OSes and a launcher-provided environment variable on Darwin.
- `VG_(check_executable)` implements Valgrind-side execute-permission checks, including setuid/setgid and Linux file capability rejection unless explicitly allowed.
- Socket helpers include byte-order functions, `VG_(connect_via_socket)`, `VG_(socket)`, `VG_(write_socket)`, `VG_(getsockname)`, `VG_(getpeername)`, `VG_(getsockopt)`, and `VG_(setsockopt)`.
- Path helpers `VG_(basename)`, `VG_(dirname)`, `VG_(realpath)`, `VG_(tmpdir)`, and `VG_(mkstemp)` provide libc-like behavior using Valgrind allocation and syscall wrappers.

## Control Flow

Most functions select syscall numbers with `VGO_*` or `VGP_*` conditionals, call `VG_(do_syscall*)`, and convert `SysRes` to the API's conventional return style. `VG_(safe_fd)` duplicates a descriptor at or above `VG_(fd_hard_limit)`, closes the original, and sets close-on-exec; failure is fatal because descriptor isolation is a core invariant.

Stat operations first clear the portable output buffer, try the newest syscall where available, and fall back when the kernel reports `ENOSYS`. Linux `stat`/`fstat` prefer `statx`; older Linux and Darwin use `stat64` or `stat`; Solaris and FreeBSD use their OS-specific `fstatat` or legacy structures.

`VG_(mkstemp)` builds a pathname under `TMPDIR`, `VG_TMPDIR`, or `/tmp`, opens it with create/exclusive flags, and immediately moves the descriptor into the safe range. `VG_(connect_via_socket)` parses an IPv4 address and optional port, creates a stream socket, connects, and returns either the socket descriptor or a parse/connect failure code.

## Dependencies

This file depends on Valgrind core headers for basics, syscall numbers, debug logging, assertions, string/memory helpers, file and process public APIs, client state, allocation, and syscall execution. It depends heavily on `pub_core_vki.h` for kernel-facing structures and constants.

## Integration Points

The file is a foundation for core logging, launcher setup, debuginfo loading, process execution, and any core component that needs kernel file or socket services before libc can be trusted. `m_libcprint.c` uses the write/socket APIs for logging sinks, and `m_libcproc.c` uses path and descriptor resolution for client metadata and process spawning.

## Risks

The main risk is ABI drift: syscall availability, argument packing, and structure layouts differ by OS, architecture, and kernel version. Descriptor isolation depends on `VG_(fd_hard_limit)` being initialized correctly. Static buffers in filename and path helpers are overwritten on subsequent calls and are not reentrant. The fallback `realpath` is intentionally limited and resolves only a simple symlink/relative-path subset.

## Test and Build Signals

Good signals include successful builds across Linux, Darwin, Solaris, and FreeBSD targets, especially 32-bit architectures with split 64-bit offset arguments. Runtime signals include clean startup logging, descriptor movement above the hard limit, correct executable permission rejection, working `--log-socket`, and path/stat behavior in file-heavy regression tests.
