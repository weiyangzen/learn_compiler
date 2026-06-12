# Research: sources/make/src/w32/include/sub_proc.h

## Purpose

`w32/include/sub_proc.h` declares the Windows subprocess abstraction used by GNU Make's job execution layer.

## Important APIs and Data Structures

- Process lifecycle APIs include `process_init()`, `process_init_fd()`, `process_begin()`, `process_cleanup()`, `process_register()`, and `process_easy()`.
- I/O APIs include `process_pipe_io()`, `process_file_io()`, `process_outbuf()`, `process_errbuf()`, `process_outcnt()`, `process_errcnt()`, and `process_pipes()`.
- Waiting and control APIs include `process_wait_for_any()`, `process_wait_for_multiple_objects()`, `process_set_handles()`, `process_kill()`, and process table sizing helpers.
- Status APIs include `process_errno()`, `process_last_err()`, `process_exit_code()`, and `process_signal()`.

## Control Flow

The header is declarative. Windows job code creates a process handle object, begins execution with argv/env/exec path metadata, optionally attaches pipe or file I/O, waits through the process table, queries status/output, then cleans up.

## Dependencies

The declarations use Win32 `HANDLE`, `DWORD`, `BOOL`, and C `char **` environment vectors. The implementation is in the Windows subprocess sources outside this listed subset.

## Integration Points

This interface bridges generic make job scheduling to Windows process creation and I/O. It also works with environment block conversion in `w32/subproc/misc.c` and error mapping through Windows-specific support.

## Risks

The API exposes opaque process objects as `HANDLE`, so type confusion with raw Win32 process handles is possible if callers bypass the abstraction. Environment and pipe ownership rules must match the implementation. Process table sizing functions are important for jobserver/concurrency behavior.

## Test and Build Signals

Signals include Windows recipe execution, stdout/stderr capture, stdin pipe handling, process killing, wait-for-any behavior under parallel builds, process table limit tests, and cleanup under failure paths.
