# Research: sources/valgrind/helgrind/tests/filter_freebsd.awk

## Purpose
This awk filter normalizes FreeBSD Helgrind stderr stack traces around pthread, rwlock, mutex, condition-variable, and semaphore intercept wrappers.

## Important APIs/Data Structures
The rules match `*_WRK (hg_intercepts.c` stack frames and use `getline` to inspect or synthesize the following canonical libc/pthread frame. Function names are normalized to Linux-like expected forms such as `pthread_create@*`, `pthread_cond_wait@*`, and plain `sem_wait`.

## Control Flow
Each special rule prints the current wrapper frame, consumes the next line, and prints either a normalized replacement or the original next line. The final default rule prints all unmatched input.

## Dependencies
It depends on awk and on upstream filtering by `filter_stderr_basic`/`filter_addresses` before FreeBSD-specific normalization.

## Integration Points
`filter_stderr` invokes this file when `os_test freebsd` succeeds. It makes the common expected stderr files usable for many tests across FreeBSD and Linux-like pthread stack shapes.

## Risks
The filter assumes two-line wrapper/callee adjacency; optimizer or libc changes can insert/remove frames and break normalization.

## Test/Build Signals
Helgrind stderr comparisons should remain stable on FreeBSD for tests involving intercepted pthread and semaphore APIs.
