# Research: sources/make/src/w32/w32os.c

## Purpose
Windows OS adaptation layer for GNU Make. It detects stdio handle availability and combined output streams, creates anonymous temporary files, implements the Windows semaphore jobserver, implements output-sync mutex inheritance, and wraps file-descriptor handle inheritance.

## Important APIs/Data Structures
Important APIs include `check_io_state`, `os_anontmp`, jobserver functions (`jobserver_setup`, `jobserver_parse_auth`, `jobserver_get_auth`, `jobserver_enabled`, `jobserver_clear`, `jobserver_release`, `jobserver_acquire_all`, `jobserver_acquire`), output-sync functions (`osync_setup`, `osync_get_mutex`, `osync_parse_mutex`, `osync_acquire`, `osync_release`, `osync_clear`), `fd_inherit`, `fd_noinherit`, `fd_set_append`, `fd_reset_append`, and `get_handle_for_fd`. State includes static `jobserver_semaphore_name`, `jobserver_semaphore`, and `osync_handle`.

## Control Flow
`check_io_state` lazily probes stdin/stdout/stderr handles and compares stdout/stderr by handle, console mode, or file identity. `os_anontmp` chooses `%TEMP%` or the current directory, generates process-local names, opens a temporary delete-on-close file, and retries until unique. Jobserver setup creates or opens a named semaphore, exposes its name to children, releases/acquires tokens, and waits on the semaphore plus active child process handles. Output sync creates an inheritable mutex, serializes it as a hex handle string for children, and waits/releases around synchronized output.

## Dependencies
Depends on Windows handle/semaphore/mutex APIs, Make's `os.h`, `sub_proc.h`, `w32err.h`, `debug.h`, and path/handle helpers. The jobserver branch depends on `MAKE_JOBSERVER`; output sync is excluded by `NO_OUTPUT_SYNC`.

## Integration Points
Integrates with the Windows subprocess table in `sub_proc.c` so jobserver acquisition can unblock when a child exits. It also feeds Make's output synchronization protocol by passing mutex handles through recursive invocations.

## Risks
Risks include semaphore leaks, inherited mutex handles that become invalid across process boundaries, incorrect stdout/stderr equivalence detection for unusual devices, temporary file collisions or unwritable temp directories, and no Windows load-detection support in `jobserver_acquire`. `fd_set_append` is a stub returning failure, so callers must tolerate missing append-mode support.

## Test/Build Signals
Build signals are Windows builds with `MAKE_JOBSERVER` and output sync enabled. Runtime tests should cover `-j` jobserver behavior, recursive make inheritance, output synchronization, closed or redirected standard handles, and temporary-file creation under unwritable `%TEMP%`.
