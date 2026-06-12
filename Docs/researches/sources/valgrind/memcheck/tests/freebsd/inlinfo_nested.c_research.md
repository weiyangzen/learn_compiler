# Research: sources/valgrind/memcheck/tests/freebsd/inlinfo_nested.c

## Purpose
- Memcheck debug-info regression source for inline-frame reporting in `inlinfo_nested`.
- File type: C test source; approximate size: 78 lines.

## Important APIs/Data Structures
- Headers: `../../memcheck.h`.
- Functions/entry points: `fun_d`, `fun_c`, `fun_b`, `fun_a`, `fun_noninline_m`, `fun_noninline_o`, `fun_f`, `fun_e`, `fun_noninline_n`, `main_nested`.
- Macros/constants: `INLINE`.
- Data structures: none visible in the source.
- External APIs exercised: `VALGRIND_*`.

## Control Flow
- `main` drives the test setup, invokes the target libc/kernel operation, checks return values or diagnostics, and exits with testsuite-visible status.
- Notable flow features: branches on syscall return values.

## Dependencies
- system/local headers: `../../memcheck.h`.
- Valgrind public client-request headers/macros.
- FreeBSD libc/kernel ABI and FreeBSD-only test runner.

## Integration Points
- FreeBSD-specific Memcheck regression directory.
- Integrated as a small executable whose behavior is observed under Memcheck by the testsuite harness.

## Risks
- host/ABI sensitivity because the tested interfaces are FreeBSD-specific.

## Test/Build Signals
- compiled as a standalone Memcheck regression executable by the testsuite.
- contains Valgrind client requests or runtime checks.
- expected-output and `.vgtest` files are intentionally not analyzed for this work item.
