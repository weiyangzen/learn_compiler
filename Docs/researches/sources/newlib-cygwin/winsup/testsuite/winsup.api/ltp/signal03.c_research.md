# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/signal03.c

## Purpose
`signal03.c` is an LTP/Cygwin API regression test for the non-maskable semantics of `SIGKILL`. It verifies that attempts to install a catch handler, ignore handler, or default handler for `SIGKILL` fail with `EINVAL`, and that a child process is still terminated when the parent sends `SIGKILL`.

## Important APIs/Data Structures
The central APIs are `signal()`, `kill()`, `fork()`, `wait()`, `pipe()`, `fcntl(O_NONBLOCK)`, `alarm()`, `pause()`, and the LTP harness macros from `test.h` and `usctest.h`. `struct ipc_t` carries child status, result text, and syscall timing through the pipe. Constants such as `CATCH_TEST`, `IGNORE_TEST`, `PASS_FLAG`, `FAIL_FLAG`, `GO_FLAG`, `SIG_CAUGHT`, and `SIG_IGNORED` encode the parent/child protocol.

## Control Flow
`main()` parses standard LTP options, calls `setup()`, then loops over `do_test(CATCH_TEST)`, `do_test(IGNORE_TEST)`, and `sigdfl_test()`. `do_test()` forks. The child attempts `signal(SIGKILL, catchsig)` or `signal(SIGKILL, SIG_IGN)`, sends pass/fail IPC, signals readiness, then pauses. The parent waits for readiness, sends `SIGKILL`, waits for termination, and confirms the child died from that signal. `sigdfl_test()` directly checks `signal(SIGKILL, SIG_DFL)`.

## Dependencies
The file depends on POSIX signal/process primitives, pipe IPC, nonblocking file descriptor flags, and the LTP harness globals `Tst_count`, `tblock`, `TEST_RETURN`, and `TEST_ERRNO`. The `SIG_PF` typedef is selected for Linux or Cygwin.

## Integration Points
It is integrated as a `winsup.api/ltp` executable with `TCID = "signal03"` and `TST_TOTAL = 5`. It uses `tst_tmpdir()`/`tst_rmdir()` even though the test does not create normal test files, preserving the standard LTP lifecycle.

## Risks
The test relies on timing and IPC ordering; missed pipe messages or alarms can turn a real syscall behavior check into `TBROK`. The child installs `p_timeout_handler` rather than `c_timeout_handler` for `SIGALRM`, so timeout cleanup in the child follows the parent cleanup path. Some result formatting uses integer formats for values derived from function pointers/longs, which is fragile on wider ABIs.

## Test/Build Signals
A passing run emits successes for rejecting catch/ignore/default changes and for killing children with `SIGKILL`. Build signals include availability of `sig_t` on Linux or `sighandler_t` on Cygwin, plus LTP support for timing aggregation through `struct tblock`.
