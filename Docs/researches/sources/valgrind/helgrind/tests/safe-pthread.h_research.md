# Research: sources/valgrind/helgrind/tests/safe-pthread.h

## Purpose
This helper header wraps `pthread_rwlock_unlock` so tests can safely exercise invalid rwlock unlocks on glibc versions that may execute `xend` and raise a signal.

## Important APIs/Data Structures
It defines a file-static `sigjmp_buf env`, `sigill_handler`, `segv_handler`, and `safe_pthread_rwlock_unlock()`. A macro replaces `pthread_rwlock_unlock` with the safe wrapper.

## Control Flow
The wrapper installs SIGILL and SIGSEGV handlers, calls the real `pthread_rwlock_unlock` inside `sigsetjmp`, converts recognized signal paths into a benign return value, restores handlers, and returns.

## Dependencies
It depends on pthreads, POSIX signals, `sigsetjmp/siglongjmp`, errno values, and assertions that validate the x86 `xend` opcode for SIGILL cases.

## Integration Points
Tests such as `tc12_rwl_trivial.c` and `tc20_verifywrap.c` include this header so invalid rwlock operations produce Helgrind diagnostics without aborting the test process.

## Risks
The static jump buffer and signal handler are process-global and not thread-safe as a general library; it is suitable only for bounded test use. Opcode assertions are architecture-sensitive.

## Test/Build Signals
Passing tests continue after invalid `pthread_rwlock_unlock` operations and still allow Helgrind to report the misuse.
