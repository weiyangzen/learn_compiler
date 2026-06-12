# Research: sources/newlib-cygwin/winsup/cygwin/spawn.cc

## Purpose
This file implements Cygwin process creation APIs and the heavy worker path behind spawn, exec overlay, system-style waits, and posix_spawn synchronization. It maps POSIX argv/env/fd/process semantics onto Windows `CreateProcessW` and Cygwin child bootstrap structures.

## Important APIs/data structures
- Executable lookup: `perhaps_suffix`, `find_exec`, and `iscmd`.
- Main worker: `child_info_spawn::worker`.
- Exported spawn APIs: `spawnve`, `spawnl`, `spawnle`, `spawnlp`, `spawnlpe`, `spawnv`, `spawnvp`, `spawnvpe`, and `cwait`.
- Arg/script handling: `av::setup`, including executable detection, script shebang handling, `/bin/sh` fallback for exec-path calls, argv rewriting, and Cygwin executable detection.
- `system_call_handle` temporarily ignores `SIGINT`/`SIGQUIT` and blocks `SIGCHLD` for `_P_SYSTEM`.
- posix_spawn helpers: `__posix_spawn_sem_create`, `__posix_spawn_sem_release`, `__posix_spawn_sem_wait_and_close`, and `__posix_spawn_execvpe`.
- Global `child_info_spawn ch_spawn` supports exec overlay paths.

## Control flow
`find_exec` checks a direct path first when appropriate, then searches `PATH` or a supplied path list, applying Cygwin executable suffix rules and access checks. `spawnve` validates the mode and dispatches to either the global exec overlay `ch_spawn` or a local `child_info_spawn`.

`child_info_spawn::worker` validates inputs, computes spawn vs exec type, allocates `cygheap_exec_info`, finds and validates the target executable, builds an argv object and command line, prepares environment blocks, records child metadata, configures startup info and inherited stdio handles, sets process creation flags, handles Cygwin vs native process differences, and prepares fork/exec IPC state.

The worker then deimpersonates as needed, creates or reuses a Cygwin pid, locks cygheap, calls `CreateProcessW` or `CreateProcessAsUserW`, restores state on failure, sets up pinfo/winpid links, duplicates shared handles into the child, resumes suspended children, synchronizes with Cygwin child initialization, and returns according to mode: overlay exits the current process, wait/system waits via `waitpid`, detach forgets the child, and nowait modes return the Cygwin pid.

`av::setup` opens and inspects the target file, distinguishes PE executables from scripts, detects Cygwin executables, handles unreadable-but-executable ACL cases, parses shebang interpreters and optional first args, and duplicates fd state for Cygwin children. posix_spawn helpers use an inheritable NT semaphore so the parent can distinguish successful exec startup from child failure.

## Dependencies
The file depends on process/security/path/fhandler/dtable/cygheap infrastructure, child-info definitions, environment building, signal/proc tracking, Windows process and desktop APIs, NT file/mapping APIs, terminal spawn helpers, rlimit collection, strace, and newlib's posix_spawn integration.

## Integration points
This is central to Cygwin process lifecycle. It integrates with `sigproc.cc` for child tracking and exec cleanup, fd inheritance/fixup through `cygheap->fdtab`, terminal/console setup through `fhandler_termios` and `fhandler_console`, environment construction, user impersonation/setuid handling, strace child reporting, and POSIX wait semantics.

## Risks
The worker has many failure rollback paths involving inherited handles, pinfo state, cygheap locks, impersonation, and exec sendsig restoration. Native vs Cygwin process creation diverges in important ways. Script parsing and executable detection must avoid launching non-executable files incorrectly. Exec overlay changes the current process identity and must coordinate with signal handles and child handoff. Fixed-size varargs arrays in `spawnl*` accept up to 256 entries and rely on caller termination.

## Test/build signals
Tests should cover direct spawn, PATH search, missing/empty program names, directories, `.exe` suffix resolution, scripts with shebang and without shebang, Cygwin and native children, all spawn modes, exec overlay success/failure, stdio handle inheritance and close-on-exec, setuid/process-as-user paths, detached/background console behavior, posix_spawn semaphore success/failure, and wait/system signal semantics. Build signals include all child-info, environment, fhandler, and Windows process API dependencies compiling together.
