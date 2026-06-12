# Research: sources/valgrind/auxprogs/posixtestsuite-1.5.1-diff.txt

## Purpose
`posixtestsuite-1.5.1-diff.txt` is a stored patch/diff for adapting POSIX Test Suite 1.5.1 to Valgrind-based runs and quicker local validation.

## Important APIs/Data Structures
- The diff enables recommended `LDFLAGS` with `_XOPEN_SOURCE=600`, pthreads, realtime, and math libraries.
- `Makefile` changes reduce `TIMEOUT_VAL` from 120 to 15 and add `$(GRIND)` before test execution.
- `run_tests` gains an `ALL` selector and documents the `GRIND` environment variable.
- `locate-test` changes reorder `find` predicates for compatibility.
- A `pthread_spin_lock` signal handler is changed from `pthread_exit(0)` to `exit(0)`.

## Control Flow
The file is not executable. When applied to a POSIX testsuite tree, its changes make test recipes log the active `GRIND` command, run test binaries and shell tests through `$(GRIND)`, and allow a single `ALL` mode to execute all supported POSIX areas.

## Dependencies
It depends on the original POSIX Test Suite 1.5.1 source layout and GNU patch-compatible unified diff application. The modified suite expects shell, make, compiler, pthread, realtime, and math library support.

## Integration Points
It integrates the external POSIX suite with Valgrind by making Valgrind invocation an environment-controlled prefix. The companion `posixtestsuite-1.5.1-diff-results` helper ignores the new `GRIND=` log annotations when comparing outputs.

## Risks
- The shorter timeout changes test behavior and can hide slow-but-correct cases.
- The patch is tied to exact historical source paths and line contexts.
- Injecting `GRIND` into all runs changes process timing and signal behavior.
- `ALL` manually enumerates categories and may omit future suite additions.

## Test/Build Signals
Signals are successful patch application to an unmodified 1.5.1 tree, successful build with the updated `LDFLAGS`, runnable `GRIND="vg-in-place --tool=none" ./run_tests ALL`, and comparable native versus Valgrind result files after filtering.
