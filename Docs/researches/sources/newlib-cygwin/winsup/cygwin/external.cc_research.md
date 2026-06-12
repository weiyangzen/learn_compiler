# Research: sources/newlib-cygwin/winsup/cygwin/external.cc

## Purpose

`external.cc` implements `cygwin_internal`, a variadic escape hatch used by external programs and Cygwin components to query or control Cygwin internals. It exposes process information, mount/cygdrive data, tracing controls, environment conversion, security helpers, PID translation, account lookup helpers, debug/exit helpers, and other compatibility hooks.

## Important APIs/Data Structures

- Exported API: `cygwin_internal(cygwin_getinfo_types t, ...)`.
- `fillout_pinfo` fills a static `external_pinfo` from Cygwin pinfo or native Windows process data.
- Static `winpids pids` enumerates process IDs for pinfo queries.
- `get_cygdrive_info` wraps mount-table cygdrive prefix/flag lookup.
- `check_ntsec` reports ACL support for a path.
- `create_winenv` builds or synchronizes Windows environment blocks from POSIX environments.
- `exit_process` wraps `ExitProcess`/`TerminateProcess` while updating Cygwin parent-visible exit status.

## Control Flow

`fillout_pinfo` optionally iterates through process IDs when `CW_NEXTPID` is set. For native Windows processes without Cygwin procinfo, it synthesizes a Cygwin PID above `MAX_PID`; for Cygwin processes, it copies pid, ppid, pgid, sid, uid/gid, resource usage, state, console tty, and program names into a static result.

`create_winenv` calls `build_env`, frees the returned argv-style environment, and either returns a Windows environment block to the caller or synchronizes the current process Windows environment with `SetEnvironmentVariableW`.

`cygwin_internal` switches on the requested `CW_*` code. Simple cases return constants or pointers. More involved cases translate PIDs, send tracing signals, allocate command lines, check ACL support, convert Windows errors to errno, build security attributes, extract domain/user names, set LSA passwords, expose startup argv/envp, invoke debug startup, convert environment blocks, manage drive maps, enumerate passwd/group entries, map SIDs, derive Cygwin names from Windows names, and copy exception records from `siginfo_t`.

`exit_process` uses `fillout_pinfo` and writable `pinfo` mapping to set the Cygwin exit code for the current process before calling `TerminateProcess` or `ExitProcess`.

## Dependencies

- Process state: `pinfo`, `winpids`, `shared_info`, `child_info`, `cygheap`.
- Mount/path/security: `mount_table`, `path_conv`, `security_descriptor`, `set_security_attribute`, SID helpers.
- Environment conversion: `build_env` from `environ.cc`.
- Signals/tracing: `sig_send`, `strace`.
- Account database helpers from pwd/group subsystems.
- Windows APIs: `GetCurrentProcessId`, `TerminateProcess`, `ExitProcess`, `SetEnvironmentVariableW`, `LookupAccountNameW`.

## Integration Points

- This is a public-ish internal ABI for external tools that need Cygwin data without linking against deeper internals.
- `errno.cc` is exposed via `CW_GET_ERRNO_FROM_WINERROR` and `CW_STRERROR`.
- `exceptions.cc` is exposed via `CW_DEBUG_SELF`, `CW_EXCEPTION_RECORD_FROM_SIGINFO_T`, and historical exception initialization hooks.
- `environ.cc` is used by `CW_SYNC_WINENV` and `CW_CVT_ENV_TO_WINENV`.
- `dtable/fhandler/base.cc` indirectly receive `CW_PERFILE` by setting the global `perfile_table`.

## Risks

- `cygwin_internal` is variadic and type-unsafe; each `CW_*` case assumes exact argument types and order.
- Several returned pointers are static or heap-owned by the caller depending on case; misuse can lead to stale data or leaks.
- `fillout_pinfo` uses static iteration state for `CW_NEXTPID`, so concurrent callers can interfere.
- Many cases return `0`, `1`, or `(uintptr_t)-1` with inconsistent conventions inherited from historical APIs.
- Some hooks are no-ops or compatibility stubs, so callers must not assume full behavior for all enum values.

## Test/Build Signals

- Build signals include enum/value agreement with public Cygwin headers and struct layout agreement for `external_pinfo`.
- Runtime tests should cover pinfo lookup for Cygwin and native processes, PID translation, cygdrive info, strace toggling failure/success, environment conversion return ownership, ACL/security queries, errno mapping, SID-to-user/group helpers, drive map allocation/free, and default `ENOSYS` behavior for unknown requests.
