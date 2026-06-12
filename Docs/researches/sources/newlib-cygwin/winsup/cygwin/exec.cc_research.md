# Research: sources/newlib-cygwin/winsup/cygwin/exec.cc

## Purpose

`exec.cc` implements the POSIX `exec*` family as thin wrappers around Cygwin's `spawnve` overlay mode. It handles varargs forms, PATH-searching forms, environment-passing variants, `fexecve`, and an unsupported compatibility stub.

## Important APIs/Data Structures

- Exported APIs: `execl`, `execle`, `execlp`, `execv`, `execve`, `execvp`, `execvpe`, `fexecve`, and `sexecve_is_bad`.
- `spawnve(_P_OVERLAY, ...)` is the central execution backend.
- `_P_PATH_TYPE_EXEC` marks calls where a PATH-resolved executable path is passed.
- `find_exec` resolves executable names through `PATH` for `execlp`, `execvp`, and `execvpe`.
- `environ` supplies the current environment when the API variant does not pass `envp`.
- `cygheap_fdget` supplies the fhandler for `fexecve`.

## Control Flow

`execl`, `execle`, and `execlp` collect varargs into a fixed local `argv[1024]` array until a null terminator. `execle` then reads the next vararg as `envp`. `execlp` performs a PATH search with `find_exec` before calling `spawnve`.

`execv` and `execve` directly forward the provided vector and either current or explicit environment. `execvp` and `execvpe` resolve `file` through `PATH` using `find_exec` and forward to `spawnve` with `_P_OVERLAY | _P_PATH_TYPE_EXEC`.

`fexecve` validates the fd with `cygheap_fdget` and then uses the fhandler path conversion's Win32 path (`cfd->pc.get_win32()`) as the executable path. `sexecve_is_bad` reports `ENOSYS` and returns zero.

## Dependencies

- Process spawning: `spawnve` from Cygwin/process runtime.
- Path lookup: `find_exec`, `path_conv`, `FE_NNF`.
- Environment: `environ` from `environ.cc`.
- Descriptor lookup for `fexecve`: `cygheap_fdget` and fhandler path conversion state.
- Error/logging: `set_errno`, `syscall_printf`.

## Integration Points

- `dtable.cc` and fhandler path state matter for `fexecve`.
- `environ.cc` determines the environment block eventually passed by spawn for variants using `environ`.
- Fork/exec fd fixup in `dtable.cc` is downstream of the overlay spawn path.
- `_execve` is exported as an alias for newlib.

## Risks

- Varargs forms use a fixed 1024-entry stack array and do not bounds-check argument count.
- PATH-search failure passes an empty string to `spawnve` via `find_exec(...) ?: ""`; the final errno depends on spawn/path behavior.
- `fexecve` executes by path stored in the fhandler, not by an immutable open file handle, so path replacement races may differ from systems with true fd execution.
- Varargs type correctness is entirely caller-dependent.

## Test/Build Signals

- Build signals include availability of `_P_OVERLAY`, `_P_PATH_TYPE_EXEC`, `find_exec`, and the `EXPORT_ALIAS` macro.
- Runtime tests should cover direct path exec, PATH exec, explicit environment exec, invalid fd `fexecve`, valid fd `fexecve`, argument vector termination, and newlib `_execve` alias linkage.
