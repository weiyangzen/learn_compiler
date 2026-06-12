# Research: sources/valgrind/memcheck/tests/amd64-freebsd/Makefile.am

## Purpose
Automake manifest for amd64 FreeBSD Memcheck tests, focused on syscall argument checking and FreeBSD allocation/syscall wrappers.

## Important APIs/Data Structures
Defines `dist_noinst_SCRIPTS` for `filter_stderr` and `filter_arg_check`, `EXTRA_DIST` for `.vgtest` and `.stderr.exp` files, `check_PROGRAMS` for `posix_fadvise`, `posix_fallocate`, `reallocarray`, `reallocf`, and `scalar_arg_check`, and appends `@FLAG_M64@` to compile/assembly flags.

## Control Flow
Automake includes the shared tool-test rules, packages expected files, builds all listed programs for amd64 FreeBSD, and applies warning suppressions to tests that intentionally use uninitialized values or huge allocation sizes.

## Dependencies
Depends on `$(top_srcdir)/Makefile.tool-tests.am`, FreeBSD libc APIs, and configure substitutions such as `@FLAG_M64@`, `@FLAG_W_NO_UNINITIALIZED@`, and `@FLAG_W_ALLOC_SIZE_LARGER_THAN@`.

## Integration Points
Selected by the top-level tests Makefile when `VGCONF_PLATFORMS_INCLUDE_AMD64_FREEBSD` is true. Its filters normalize Valgrind output before comparison.

## Risks
Leaving a test out of `EXTRA_DIST` or `check_PROGRAMS` breaks packaging or execution. Dropping warning flags can turn intentional undefined inputs into build failures under strict compilers.

## Test/Build Signals
Signals are successful 64-bit builds on FreeBSD/amd64 and harness comparisons against the listed stderr expectations.
