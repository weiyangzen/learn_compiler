# Research: sources/valgrind/none/tests/pth_cancel2.c

## Purpose
This example-style test checks safe use of cancellation around blocking file I/O. It demonstrates temporarily switching asynchronous cancellation to deferred cancellation while calling non-async-safe routines.

## Important APIs/data structures
The macros `async_cancel_safe_read` and `async_cancel_safe_write` save the old cancel type, set `PTHREAD_CANCEL_DEFERRED`, perform `read` or `write`, restore the old type, and call `pthread_testcancel`. `fd` is a temporary file descriptor.

## Control flow
`main()` opens `.ktemp`, starts an I/O thread and a killer thread, joins both, closes the file, and unlinks it. `io()` loops writing and reading twenty bytes. `killer()` sleeps one second and cancels the I/O thread.

## Dependencies
The source depends on POSIX threads, cancellation APIs, file I/O (`open`, `read`, `write`, `close`, `unlink`), and Unix permissions.

## Integration points
It exercises Valgrind's thread cancellation, file-descriptor tracking, and syscall interruption behavior while cancellation state changes around syscalls.

## Risks
The temporary file `.ktemp` is created in the current working directory and may be left behind on abnormal termination. The loop relies on cancellation arriving to finish.

## Test/build signals
Success is quiet normal exit after the killer cancels the I/O thread and cleanup removes `.ktemp`. Hangs suggest cancellation delivery or cancellation-point handling failed.
