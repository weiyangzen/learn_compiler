# Research: sources/valgrind/memcheck/tests/freebsd/scalar.h

## Purpose
- Shared harness declarations/macros for the FreeBSD scalar syscall tests.
- File type: C header; approximate size: 49 lines.

## Important APIs/Data Structures
- Headers: `assert.h`, `errno.h`, `stdio.h`, `stdlib.h`, `unistd.h`, `sys/syscall.h`.
- Functions/entry points: none visible in the source.
- Macros/constants: `GO`, `SY`, `FAIL`, `FAIL_ERRORCODE`, `SUCC`, `FAILx`, `FAKE_GO`, `FAKE_SY`.
- Data structures: none visible in the source.
- External APIs exercised: `syscall`.

## Control Flow
- This header has no standalone runtime flow; consumers include it to share declarations, macros, or helper definitions.

## Dependencies
- system/local headers: `assert.h`, `errno.h`, `stdio.h`, `stdlib.h`, `unistd.h`, `sys/syscall.h`.
- FreeBSD libc/kernel ABI and FreeBSD-only test runner.

## Integration Points
- FreeBSD-specific Memcheck regression directory.
- FreeBSD scalar syscall harness.

## Risks
- host/ABI sensitivity because the tested interfaces are FreeBSD-specific.

## Test/Build Signals
- validated indirectly through sources that include this header.
- uses assertions as local pass/fail guards.
- emits stderr diagnostics that the harness may compare or filter.
- emits stdout that may be compared against expected output.
- expected-output and `.vgtest` files are intentionally not analyzed for this work item.
