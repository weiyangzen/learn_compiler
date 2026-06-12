# Research: sources/valgrind/memcheck/tests/freebsd/access.c

## Purpose
- FreeBSD access/eaccess Memcheck syscall-parameter regression probe.
- File type: C test source; approximate size: 43 lines.

## Important APIs/Data Structures
- Headers: `unistd.h`, `stdio.h`, `fcntl.h`, `string.h`, `stdlib.h`.
- Functions/entry points: `main`.
- Macros/constants: none visible in the source.
- Data structures: none visible in the source.
- External APIs exercised: `access`, `eaccess`, `free`, `fcntl`.

## Control Flow
- `main` drives the test setup, invokes the target libc/kernel operation, checks return values or diagnostics, and exits with testsuite-visible status.
- Notable flow features: branches on syscall return values.

## Dependencies
- system/local headers: `unistd.h`, `stdio.h`, `fcntl.h`, `string.h`, `stdlib.h`.
- FreeBSD libc/kernel ABI and FreeBSD-only test runner.

## Integration Points
- FreeBSD-specific Memcheck regression directory.
- Integrated as a small executable whose behavior is observed under Memcheck by the testsuite harness.

## Risks
- host/ABI sensitivity because the tested interfaces are FreeBSD-specific.
- allocator diagnostics are sensitive to Memcheck wrapper semantics and compiler/runtime changes.

## Test/Build Signals
- compiled as a standalone Memcheck regression executable by the testsuite.
- emits stderr diagnostics that the harness may compare or filter.
- expected-output and `.vgtest` files are intentionally not analyzed for this work item.
