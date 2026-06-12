# Research: sources/make/src/w32/subproc/sub_proc.c

## Purpose
Windows process management backend for GNU Make. It creates child processes, prepares inherited stdio handles, models process handles as `sub_process` records, waits for children beyond the native `MAXIMUM_WAIT_OBJECTS` chunk size, and adapts command execution to Windows path, shell-script, batch-file, and quoting behavior.

## Important APIs/Data Structures
Core data structure is `sub_process`, holding parent/child pipe handles, optional buffered I/O fields, process handle in `pid`, exit status, signal, and last Windows/local errors. Public APIs include `process_init`, `process_init_fd`, `process_begin`, `process_easy`, `process_register`, `process_wait_for_any`, `process_file_io`, `process_kill`, `process_cleanup`, `process_table_*`, `process_set_handles`, and `process_wait_for_multiple_objects`. Internal helpers include `find_file`, `batch_file_with_spaces`, `process_adjust_wait_state`, `process_wait_for_any_private`, and `make_command_line`.

## Control Flow
Launch flow allocates a `sub_process`, prepares pipe or supplied stdio handles, resolves `exec_path` against the child's PATH, detects shebang scripts, rewrites Unix-style absolute commands through `SHELL -c` when needed, constructs a CreateProcess command line, optionally builds an environment block with `arr2envblk`, then calls `CreateProcess`. Wait flow registers child records in `proc_array`, builds a handle array, waits directly for up to `MAXIMUM_WAIT_OBJECTS` or scans chunks for larger arrays, removes completed children from the table, closes parent pipe ends, and records exit code or `SIGINT` for `CONTROL_C_EXIT`. Failed launches are converted by `process_easy` into fake completed children so higher-level job code can observe the failure through normal wait paths.

## Dependencies
Depends on GNU Make internals (`makeint.h`, `filedef.h`, `variable.h`, `proc.h`, `debug.h`, `os.h`), Windows APIs (`CreateProcess`, `CreatePipe`, `SearchPath`, `WaitForMultipleObjects`, `GetExitCodeProcess`, `DuplicateHandle`, `TerminateProcess`), C runtime handle conversion, and the jobserver state queried through `jobserver_enabled`. It also depends on shell variables through `expand_variable("SHELL", 5)` and environment block conversion outside this file.

## Integration Points
This is the implementation behind Make's Windows child process abstraction used by job execution, jobserver waits, output synchronization paths that need inheritable handles, and recursive shell invocations. `w32os.c` relies on `process_table_usable_size`, `process_table_actual_size`, `process_set_handles`, and `process_wait_for_multiple_objects` for semaphore jobserver waits.

## Risks
High-risk areas are Windows command-line quoting, batch files whose paths contain whitespace, PATH lookup mismatch between Make's environment and recipe environment, handle inheritance leaks, stale fake-exit accounting after launch failure, and chunked waiting semantics that only support wait-any with zero or infinite timeout. The static process table also reserves slots for jobserver and shell function usage, so incorrect sizing can deadlock parallel builds.

## Test/Build Signals
Build signals come from Windows-only compilation with the selected CRT and preprocessor modes such as `HAVE_CYGWIN_SHELL` or `HAVE_MKS_SHELL`. Runtime signals include parallel job tests, recipe execution with spaces/quotes/backslashes, missing commands, shebang scripts, batch files, closed standard handles, Ctrl-C behavior, and jobserver waits with many children.
