# Research: sources/valgrind/none/tests/amd64-solaris/Makefile.am

## Purpose
Defines AMD64 Solaris-specific Nulgrind tests, including CET/NOP, core-dump, and syscall return-value checks.

## Important APIs/Data Structures
Automake variables include distributed post-check scripts `coredump_single_thread_mdb`, `coredump_single_thread_sse_mdb`, `filter_stderr`, expected-output files in `EXTRA_DIST`, and `check_PROGRAMS` for four compiled tests.

## Control Flow
The file includes `Makefile.tool-tests.am`, registers test artifacts, enables 64-bit compile/assembly flags, and adds `@FLAG_W_NO_DEPRECATED@` to `coredump_single_thread_CFLAGS`.

## Dependencies
Depends on Solaris AMD64, Valgrind's test harness, `@FLAG_M64@`, local `mdb` post-processing scripts, and platform-specific expected outputs including illumos variants.

## Integration Points
Selected when `VGCONF_PLATFORMS_INCLUDE_AMD64_SOLARIS` is true. It ties Solaris core-dump validation and syscall ABI behavior into the Nulgrind regression suite.

## Risks
Solaris and illumos output from `mdb`, system calls, and libc can vary, requiring careful filtering and alternate expectations. Deprecation warnings are explicitly suppressed for one test.

## Test/Build Signals
`make check` should build `cet_nops_fs`, `coredump_single_thread`, `coredump_single_thread_sse`, and `syscall_return_args`, then run expected-output and post-test checks.
