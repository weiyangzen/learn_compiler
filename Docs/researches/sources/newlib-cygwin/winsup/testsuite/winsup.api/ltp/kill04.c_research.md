# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/kill04.c

## Purpose
This negative test verifies that `kill()` fails with `ESRCH` when called on a PID that no longer exists.

## Important APIs/Data Structures
The file uses `fork`, `kill`, `waitpid`, `WTERMSIG`, and LTP test macros. `TEST_SIG` is `SIGKILL`, and `exp_enos` lists `ESRCH`. Local state tracks a real child PID, a `fake_pid` child that is killed and reaped, and wait statuses.

## Control Flow
The parent forks a long-lived child and then a second child. It kills and waits for the second child, making that PID stale, then calls `TEST(kill(fake_pid, SIGKILL))`. It finally kills the first child for cleanup. The test requires the stale-PID `kill` to return `-1`, and functional mode checks `TEST_ERRNO == ESRCH`.

## Dependencies
The test depends on PID lifecycle semantics, `waitpid` reaping, and LTP errno capture. It includes `<signal.h>`, `<errno.h>`, and `<sys/wait.h>`.

## Integration Points
This validates Cygwin's process lookup behavior after a process has exited and been reaped. It also exercises cleanup of live child processes after a negative syscall test.

## Risks
PID reuse could theoretically make the stale PID valid again, especially under heavy concurrent test load, although the short interval lowers that chance. The source computes `nsig` from the cleanup child status but does not use it.

## Test/Build Signals
Expected pass is a stale-PID `kill` failure with `errno == ESRCH`. Build requires the LTP harness and POSIX process APIs.
