# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/checksignal.c

## Purpose
This Cygwin API test verifies signal restart and errno behavior around `SIGALRM`, `signal`, `sigaction`, `siginterrupt`, and interrupted `read` calls.

## Important APIs and Data Structures
- Test globals: `TCID = "checksignal"`, `TST_TOTAL = 3`, and external `Tst_count`.
- `sig_handler(int signo)` deliberately changes `errno` to `EINVAL`.
- Main uses `struct sigaction`, `pipe`, `alarm`, `read`, `close`, and LTP result APIs.

## Control Flow
The test first clears `SA_RESTART` for `SIGALRM` via `sigaction`. It then runs two iterations. Each iteration creates a pipe, installs `sig_handler` with `signal`, checks whether `signal` sets `SA_RESTART`, then clears restart behavior either by direct `sigaction` or `siginterrupt`. An alarm fires while `read` blocks on the pipe; the test expects `read` to fail with `EINTR` even though the handler overwrote `errno`. After closing descriptors, it performs one more `read` on a closed descriptor and expects `EBADF`.

## Dependencies
- `<signal.h>`, `<errno.h>`, and LTP headers `test.h`/`usctest.h`.
- POSIX pipe, alarm, and signal semantics as implemented by Cygwin.

## Integration Points
The file is a winsup API regression test using the libltp reporting framework. It exercises Cygwin's signal layer and system-call interruption path.

## Risks
- Timing depends on `alarm(1)` arriving while `read` is blocked.
- `signal(SIGALRM, sig_handler) < 0` compares a function pointer return against integer zero, reflecting legacy style.
- The expectations are Cygwin-specific; other POSIX systems may differ in whether `signal` installs restart behavior.

## Test/Build Signals
- PASS/FAIL messages include `signal() sets SA_RESTART`, interrupted read via `sigaction`, interrupted read via `siginterrupt`, and `EBADF` on closed fd.
- Final status comes from `tst_exit`.
