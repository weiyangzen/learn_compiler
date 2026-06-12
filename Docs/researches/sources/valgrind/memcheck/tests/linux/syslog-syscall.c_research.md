# Research: sources/valgrind/memcheck/tests/linux/syslog-syscall.c

## Purpose
Tests Valgrind handling of the Linux kernel `syslog` syscall as exposed through libc `klogctl`, distinct from the user-space `syslog(3)` API.

## Important APIs/data structures
Uses `klogctl(9, 0, 0)` when `HAVE_KLOGCTL` is defined, plus `config.h` and optional `<sys/klog.h>`.

## Control flow
If available, the program queries the number of unread kernel log characters, prints `Done.`, and returns an expression tied to the variable to keep it live.

## Dependencies
Depends on platform support for `klogctl`; access may also be restricted by kernel permissions.

## Integration points
Targets Memcheck syscall wrapping for kernel log control calls with null buffer arguments.

## Risks
The local variable is only assigned inside the feature-gated block, so builds without `HAVE_KLOGCTL` depend on compiler/test-harness handling. Permission failures are not treated as fatal.

## Test/build signals
Expected visible output is `Done.`; Memcheck should not report bogus buffer errors for command 9 with null buffer and zero length.
