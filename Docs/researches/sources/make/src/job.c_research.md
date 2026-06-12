# Research: sources/make/src/job.c

## Purpose
`job.c` implements GNU Make's recipe execution engine. It expands recipe lines, parses command invocations, schedules local or remote jobs under job-slot/load/jobserver limits, launches child processes across multiple platforms, captures synchronized output, reaps children, handles failures, and advances target update state.

## Important APIs and Data Structures
Global scheduler state includes `children`, `job_slots_used`, `jobserver_tokens`, `waiting_jobs`, `good_stdin_used`, `unixy_shell`, and `job_counter`. The key public functions are `child_handler()`, `reap_children()`, `new_job()`, `start_waiting_jobs()`, `free_childbase()`, `construct_command_argv()`, `child_execute_job()`, `exec_command()`, `is_bourne_compatible_shell()`, and `unblock_all_sigs()`.

`struct child` is declared in `job.h` and carries the target file, command lines, current command pointer/index, pid, output state, environment, shell batch file, and flags such as `remote`, `noerror`, `good_stdin`, `recursive`, `jobslot`, and `dontcare`.

Internal helpers include `pid2str()`, `child_error()`, `free_child()`, `start_job_command()`, `start_waiting_job()`, `job_next_command()`, `load_too_high()`, and `construct_command_argv_internal()`. Platform-specific branches support POSIX, Windows, DOS, OS/2, and VMS.

## Control Flow
`new_job()` starts the lifecycle. It first starts waiting jobs and reaps dead children, chops recipe lines, creates a child, expands command lines for the target, obtains a job slot or jobserver token, emits debug "why" messages, and calls `start_waiting_job()`.

`start_waiting_job()` decides whether the child can run immediately or must wait for load/process-table pressure. `start_job_command()` parses recipe prefixes (`@`, `+`, `-`), handles `.ONESHELL`, `-n`, `-q`, `-t`, output sync, stdin assignment, environment construction, remote execution attempts, local spawn, and command state updates.

`reap_children()` handles SIGCHLD-driven or blocking child collection. It waits for remote or local children, classifies success/question/failure, removes temporary batch files, releases stdin and jobserver state, starts subsequent recipe lines through `job_next_command()`, deletes failed targets when required, dumps synchronized output, calls `notice_finished_file()`, removes the child from the live chain, and may abort when keep-going is disabled.

`construct_command_argv()` expands `SHELL`, `.SHELLFLAGS`, and `IFS` for the target, then delegates to `construct_command_argv_internal()`. The internal parser takes a fast path when a line can be executed without a shell, and falls back to shell or temporary batch-file execution for shell metacharacters, builtins, nonstandard flags, `.ONESHELL`, or platform limitations.

`child_execute_job()` performs the platform launch. POSIX builds either use `vfork` plus `exec_command()` or `posix_spawn()`, with file actions for redirected stdin/stdout/stderr. `exec_command()` replaces the process or spawns on non-POSIX platforms, including fallback to shell execution on `ENOEXEC`.

## Dependencies
The file includes `makeint.h`, `job.h`, system process/signal/wait/load headers, and Make internals such as `commands.h`, `debug.h`, `dep.h`, `filedef.h`, `os.h`, `shuffle.h`, `variable.h`, and `warning.h`. It depends on output synchronization, jobserver APIs, remote job hooks, target environment construction, file update state, command parsing flags, load average facilities, and platform process wrappers.

## Integration Points
The update engine calls `new_job()` for targets that need recipes. `reap_children()` integrates with signal handlers and the main build loop. Jobserver functions coordinate parallelism across recursive Make instances. Remote execution hooks can divert jobs. The output subsystem controls per-line/per-target/recurse synchronization. The variable subsystem supplies target-specific `SHELL`, `IFS`, `.SHELLFLAGS`, and environment values.

## Risks
This file has high portability and concurrency risk. Signal masking must keep `children`, `job_slots_used`, and target cleanup consistent. Jobserver token accounting must match child allocation and free paths. `vfork()` code must avoid unsafe parent-state mutation in the child path. Command parsing fast paths must exactly preserve shell semantics or deliberately fall back. Windows batch-file cleanup and `.ONESHELL` transformation are sensitive to quoting and newline behavior. Load throttling uses cached and guessed load values, so scheduling behavior can vary by platform.

## Test and Build Signals
Critical tests include serial and parallel recipe execution, jobserver recursion, failure handling with `-`, `-k`, `.DELETE_ON_ERROR`, `-q`, `-n`, and `-t`, output sync modes, `.ONESHELL`, custom `SHELL` and `.SHELLFLAGS`, command lines that should avoid the shell, command lines that require shell fallback, load-limit queuing, remote-job stubs, POSIX spawn/vfork builds, and Windows batch-file behavior where applicable.
