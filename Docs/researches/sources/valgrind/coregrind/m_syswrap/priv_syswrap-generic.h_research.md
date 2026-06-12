# Research: sources/valgrind/coregrind/m_syswrap/priv_syswrap-generic.h

## Purpose
This header declares wrapper helpers and generic syscall wrapper prototypes shared across operating systems. It is the common syscall wrapper API for POSIX-like calls and shared support logic such as file descriptor tracking, address validation, memory mapping notification, ioctl fallback, and exec argument checking.

## Important APIs/Data Structures
Important helper APIs include `ML_(guess_and_register_stack)`, `ML_(valid_client_addr)`, `ML_(safe_to_deref)`, `ML_(client_signal_OK)`, `ML_(fd_allowed)`, and `ML_(fd_at_check_allowed)`.

FD tracking APIs include `ML_(record_fd_close)`, `ML_(record_fd_close_range)`, `ML_(record_fd_open_named)`, `ML_(record_fd_open_nameless)`, `ML_(record_fd_open_with_given_name)`, `ML_(fd_recorded)`, and `ML_(find_fd_recorded_by_fd)`.

Mapping and memory helper APIs include `ML_(notify_core_and_tool_of_mmap)`, `ML_(notify_core_and_tool_of_munmap)`, `ML_(notify_core_and_tool_of_mprotect)`, `ML_(notify_core_and_tool_of_madv_guard)`, `handle_sys_mprotect`, `handle_pre_sys_preadv`, `handle_post_sys_preadv`, `handle_sys_pwritev`, and `handle_pre_sys_execve`.

`ExecveType` distinguishes `EXECVE`, `EXECVEAT`, and `FEXECVE`.

## Control Flow
The file has no runtime flow. Wrapper definitions elsewhere call these helpers in PRE and POST phases. The long list of `DECL_TEMPLATE(generic, ...)` declarations exposes generic wrapper pairs for common syscalls that OS-specific syscall tables can reuse.

## Dependencies
It includes `pub_core_basics.h`, `pub_core_vki.h`, and `priv_types_n_macros.h`. The helper signatures depend on `ThreadState`, `ThreadId`, `SyscallStatus`, `SysRes`, `Addr`, `SizeT`, `Off64T`, and `struct vki_sockaddr`.

## Integration Points
This header sits between syscall table files and generic wrapper implementations. It also integrates wrappers with tool notifications through memory access checks and mapping notifications. File descriptor helpers coordinate Valgrind's fd bookkeeping with wrapper decisions and diagnostics.

## Risks
Generic wrappers are reused across OSes, so assumptions about argument order, structure layout, or fd semantics can be wrong for a specific kernel. `safe_to_deref` is explicitly not a user-visible validation mechanism, so using it as one would hide client errors. Mapping notifications must remain paired with real kernel success paths.

## Test/Build Signals
Build signals include all OS syscall tables resolving generic wrapper declarations. Runtime tests should exercise fd lifecycle tracking, `mmap`/`munmap`/`mprotect`, `execve` argument scanning, unknown ioctl direction handling, `preadv`/`pwritev`, and path-relative fd checks.
