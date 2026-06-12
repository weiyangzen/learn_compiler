# Research: sources/valgrind/gdbserver_tests/t.c

## Purpose
Main multithreaded Memcheck/gdbserver fixture for breakpoints, inferior calls, undefined-value inspection, stack unwinding, and thread control.

## Important APIs/Data Structures
Uses pthread workers, global loop counters, undefined memory via `VALGRIND_MAKE_MEM_UNDEFINED`, `int_und`, `undefined[10]`, `pi`, `sleeps`, and helper functions `whoami`, `make_error`, `level`, `loops`, and `breakme`.

## Control Flow
`main` marks selected memory undefined, reaches breakpoint markers, optionally parses sleep count, calls nested helpers, starts three threads, synchronizes loop startup via globals, emits errors/identity messages, joins selected threads, optionally probes stack-adjacent memory, and exits. Worker threads generate errors, busy loops, or repeated sleeps.

## Dependencies
Depends on pthreads, Valgrind Memcheck client requests, POSIX sleep/select/syscall APIs, and stdio.

## Integration Points
Used by many `mc*` gdbserver tests to inspect values, call functions, handle threads, and exercise Memcheck monitor output.

## Risks
Long nested loops and sleep behavior can be timeout-sensitive. `gettid_sys` appears to check `__NT_gettid` but calls `__NR_gettid`, so most builds may fall back to `getpid`; tests likely tolerate this identity behavior.

## Test/Build Signals
Expected output includes thread identity messages, undefined-value-triggered Memcheck reports under Valgrind, and stable breakpoint locations at annotated `breakme` calls.
