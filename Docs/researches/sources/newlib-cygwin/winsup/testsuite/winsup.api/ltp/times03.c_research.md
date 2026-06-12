# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/times03.c

## Purpose
`times03.c` is a functional process-accounting test for `times(2)`. It burns CPU in the parent, samples accounting values, forks a child that also burns CPU, and verifies parent and child accounting fields change as expected.

## Important APIs/Data Structures
It uses `struct tms buf1, buf2`, `times()`, `time()`, `fork()`, `waitpid()`, and `WEXITSTATUS()`. The functional checks inspect `tms_utime`, `tms_stime`, `tms_cutime`, and `tms_cstime`.

## Control Flow
`main()` parses options and calls `setup()`. It first spins and repeatedly calls `times(&buf1)` for more than five seconds to accumulate parent CPU time. In functional mode it verifies parent user/system time is nonzero and child times are initially zero. It then forks a child that spins and calls `times()` for more than ten seconds before exiting. After `waitpid()`, the parent calls `times(&buf2)` and validates that parent user time did not go backward and child user/system times are nonzero.

## Dependencies
The test depends on POSIX process accounting, process creation, wait status macros, wall-clock `time()`, and the LTP harness. It assumes the environment accounts enough user and system ticks during busy loops.

## Integration Points
The source file is `times03.c`, but the comment says `times01.c` and `TCID = "times01"`, which can collide with the smoke test. It is nevertheless the most complete `times()` functional test in this file group.

## Risks
The test is time-consuming by design and may be flaky on systems with coarse accounting, very low system time accumulation, unusual scheduler behavior, or containerized CPU accounting. It expects `tms_stime` and child system time to be nonzero, which is not guaranteed by all workloads/platforms. Result formatting uses `%d` for clock fields.

## Test/Build Signals
Passing output reports that the functionality test passed. Build requires `<sys/times.h>`, `<sys/wait.h>`, `fork()`, `waitpid()`, and LTP headers.
