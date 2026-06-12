# Research: sources/uclibc-ng/libpthread/nptl/pthread_setresgid.c

## Purpose
Builds the pthread-specific `pthread_setresgid_np` credential-changing wrapper from the shared libc `setresgid.c` implementation in single-thread wrapper mode.

## Important APIs/Data Structures
Defines `SINGLE_THREAD`, remaps the libc credential function name to `pthread_setresgid_np` or its internal form, and includes `<setresgid.c>`.

## Control Flow
All runtime control flow comes from the included libc implementation. This wrapper selects the pthread symbol name and single-thread compilation path at preprocessor time.

## Dependencies
Depends on the included libc source `<setresgid.c>`, setxid support from NPTL initialization (`SIGSETXID` and `__xidcmd`), and build-system include paths.

## Integration Points
Part of the pthread setuid/setgid propagation surface; the broader NPTL setxid machinery signals peer threads so credential changes are process-wide.

## Risks
Because behavior is hidden in the included file, macro naming must exactly match the intended exported symbol. Credential-changing wrappers are security-sensitive and depend on correct cross-thread propagation.

## Test/Build Signals
Build signals are successful inclusion and exported `_np` symbol names. Runtime tests should change credentials in threaded programs under controlled privileges and verify all threads observe consistent IDs.
