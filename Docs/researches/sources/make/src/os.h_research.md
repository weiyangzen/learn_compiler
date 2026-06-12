# Research: sources/make/src/os.h

## Purpose

`os.h` declares the operating-system abstraction layer used by GNU Make for standard descriptor state, descriptor inheritance, append-mode safety, anonymous temp files, jobserver coordination, output synchronization, and bad stdin handling for parallel jobs. It provides no-op macro implementations when a feature or platform does not support the full behavior.

## Important APIs/Data Structures

- I/O state flags: `IO_UNKNOWN`, `IO_COMBINED_OUTERR`, `IO_STDIN_OK`, `IO_STDOUT_OK`, and `IO_STDERR_OK`.
- Descriptor APIs: `check_io_state()`, `fd_inherit()`, `fd_noinherit()`, `fd_set_append()`, `fd_reset_append()`, and `os_anontmp()`.
- Jobserver APIs under `MAKE_JOBSERVER`: `jobserver_enabled()`, `jobserver_setup()`, `jobserver_parse_auth()`, `jobserver_get_auth()`, `jobserver_get_invalid_auth()`, `jobserver_clear()`, `jobserver_acquire_all()`, `jobserver_release()`, `jobserver_signal()`, `jobserver_pre_child()`, `jobserver_post_child()`, `jobserver_pre_acquire()`, and `jobserver_acquire()`.
- Output-sync APIs unless `NO_OUTPUT_SYNC`: `osync_enabled()`, `osync_setup()`, `osync_get_mutex()`, `osync_parse_mutex()`, `osync_clear()`, `osync_acquire()`, and `osync_release()`.
- `get_bad_stdin()` returns a descriptor suitable for denying stdin access to selected parallel children on POSIX-like platforms.
- Windows builds additionally declare `get_handle_for_fd()`.

## Control Flow

This header selects declarations or macro stubs based on platform and feature macros. On VMS/DOS, basic descriptor functions are simplified as always-OK or unavailable. Without `MAKE_JOBSERVER`, all jobserver calls compile to harmless defaults. With `NO_OUTPUT_SYNC`, output-sync calls compile to disabled/no-op behavior with `osync_acquire()` succeeding.

Runtime flow is implemented by platform source files such as `posixos.c`: `main.c` configures jobserver and output sync through this API, `job.c` acquires/releases tokens and prepares child descriptors, `output.c` uses I/O state and output-sync locks, and command cleanup can clear jobserver/osync state.

## Dependencies

`os.h` depends on `makeint.h` having established platform macros, feature macros, and common types. Implementations depend on POSIX fcntl/pipe/select/locking APIs in `posixos.c`, plus platform-specific equivalents elsewhere. The jobserver API also depends semantically on `job.c` token accounting and child lifecycle handling.

## Integration Points

- `main.c` uses jobserver setup, auth parsing, auth propagation, output-sync mutex setup, and cleanup.
- `job.c` uses token acquisition/release, child pre/post hooks, child-exit signaling, and bad stdin.
- `output.c` uses descriptor state, close-on-exec controls, append mode, anonymous temp files, and output-sync lock operations.
- `misc.c` uses `os_anontmp()` as the preferred anonymous temp-file provider.
- `commands.c` and fatal cleanup paths clear jobserver/output-sync resources.

## Risks

- Macro stubs can hide missing functionality at compile time; callers must tolerate disabled behavior.
- The jobserver API is signal-sensitive and descriptor-sensitive; incorrect inherit/noinherit behavior can deadlock recursive makes or leak descriptors.
- Output-sync lock APIs must be safe to clear during error and signal paths.
- Differences between FIFO and pipe jobserver auth are hidden behind strings, so malformed auth handling is important.
- Platform-specific implementations must keep the same semantic contract or higher-level code will fail in subtle ways.

## Test/Build Signals

- Build matrices with `MAKE_JOBSERVER` on/off and `NO_OUTPUT_SYNC` on/off validate both declarations and macro fallbacks.
- Parallel recursive make tests validate jobserver setup, auth propagation, invalid auth, token release, and cleanup.
- Output-sync tests validate mutex propagation and serialized dumps under parallel jobs.
- Descriptor inheritance tests should verify non-recursive children do not receive jobserver descriptors while recursive children do.
