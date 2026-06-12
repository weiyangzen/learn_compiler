# Research: sources/valgrind/helgrind/tests/filter_darwin.awk

## Purpose
This awk filter normalizes Helgrind stack traces on Darwin, especially where wrapper frames differ between intercepted `*_WRK` functions and actual pthread/libsystem frames.

## Important APIs/Data Structures
The script is a set of pattern-action rules matching functions such as `pthread_create_WRK`, `pthread_cond_*_WRK`, `mutex_lock_WRK`, `mutex_unlock_WRK`, `pthread_rwlock_*_WRK`, and `sem_*_WRK`. It uses `getline`, `match`, `sub`, `print`, and `next`.

## Control Flow
For each recognized wrapper frame, the filter prints the wrapper line, reads the next input line, and either normalizes it or injects a synthetic canonical frame. Unrecognized lines pass through unchanged.

## Dependencies
It depends on awk and on stack lines already normalized enough to contain `hg_intercepts.c` function names.

## Integration Points
`filter_stderr` invokes this file only when `os_test darwin` succeeds. It supports many Helgrind tests whose expected stderr includes pthread and semaphore wrapper frames.

## Risks
Rules that consume one extra line with `getline` can mis-handle unexpected trace layouts. Darwin symbol names and wrapper behavior may drift, requiring updates to avoid false expected-output diffs.

## Test/Build Signals
Stable Darwin-specific stderr comparisons across Helgrind tests indicate the filter is still matching current wrapper stack forms.
