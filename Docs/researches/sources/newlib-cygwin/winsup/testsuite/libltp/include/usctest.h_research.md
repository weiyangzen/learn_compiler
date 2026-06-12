# Research: sources/newlib-cygwin/winsup/testsuite/libltp/include/usctest.h

## Purpose
Defines system-call test macros and standard option globals used by LTP/USC tests.

## Important APIs/data structures
Defines `option_t`, standard option globals, `TEST_RETURN`, `TEST_ERRNO`, `TEST_VALID_ENO`, `struct tblock`, `parse_opts`, and macros `TEST`, `TEST_VOID`, `TEST_CLEANUP`, `TEST_PAUSEF`, `TEST_PAUSE`, `TEST_LOOPING`, `TEST_ERROR_LOG`, and `TEST_EXP_ENOS`.

## Control flow
Tests wrap syscalls in `TEST`, inspect `TEST_RETURN` and `TEST_ERRNO`, loop through `TEST_LOOPING`, optionally pause, log errno counts, and emit cleanup reports.

## Dependencies
Implemented by parse/options/support sources in `libltp.a`; depends on `test.h`, signals, errno, and global mutable state.

## Integration points
Core contract for most imported LTP syscall tests under `winsup.api/ltp`.

## Risks
Macros evaluate arguments directly and rely on globals, making thread-safety poor; `TEST` records `errno` after a call but does not clear it beforehand.

## Test/build signals
Build signal is LTP tests compiling; runtime signal is option-driven loop, pause, and errno-log behavior.
