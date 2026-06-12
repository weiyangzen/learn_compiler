# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/pipe08.c

## Purpose
Verifies that writing to a pipe with the read end closed generates `SIGPIPE`.

## Important APIs/Data Structures
Uses `pipefd[2]`, `sighandler(int)`, `tst_sig(NOFORK, sighandler, cleanup)`, `close(pipefd[0])`, and `write(pipefd[1], ...)`.

## Control Flow
The test warns if functional testing is disabled, creates a pipe, closes the read side, and writes to the write side. The expected result is entry into `sighandler()` with `SIGPIPE`, which reports pass.

## Dependencies
Depends on pipe descriptors, `close`, `write`, signal delivery, `SIGPIPE`, and the LTP harness.

## Integration Points
Provides signal/error behavior coverage for pipe writes in the winsup LTP suite and uses the harness signal abstraction to install a custom handler.

## Risks
If `SIGPIPE` is ignored, blocked, or converted to `EPIPE` without signal delivery by the runtime, the test may not report the intended pass. The `written` value is assigned but not used after the write.

## Test/Build Signals
Expected pass output is `got expected SIGPIPE signal`. Build requires signal constants and pipe APIs.
