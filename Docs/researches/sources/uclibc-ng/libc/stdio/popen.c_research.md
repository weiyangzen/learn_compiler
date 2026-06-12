# Research: sources/uclibc-ng/libc/stdio/popen.c

## Purpose

`sources/uclibc-ng/libc/stdio/popen.c` implements pipe-backed process streams and `pclose` status collection.

## Important APIs/Data Structures

Visible functions are `pclose; compile-time selectors are VFORK_LOCK`, `VFORK_UNLOCK; aliases/visibility entries are none`. Important data structures referenced by this file include the public ABI types implied by the function family and any internal state exposed through included implementation headers.

## Control Flow

The implementation creates a pipe, forks or vforks, wires one end to child stdin/stdout depending on mode, execs the shell command, wraps the parent end in a `FILE`, and `pclose` waits for child termination.

## Dependencies

Depends on `stdio.h`, `stdlib.h`, `paths.h`, `errno.h`, `unistd.h`, `sys/wait.h`, `bits/uClibc_mutex.h` plus the internal stdio helpers, stream locks, errno, allocation, syscall wrappers, or tempname support visible in the file.

## Integration Points

Integrates with the public stdio ABI and with lower-level uClibc stream, descriptor, allocation, and filesystem helpers used by neighboring stdio functions.

## Risks

File-descriptor leaks, close-on-exec behavior, fork locking, shell execution errors, and wait status propagation are the main integration risks.

## Test/Build Signals

Build the selected stdio objects under threaded and non-threaded uClibc configurations where applicable. Exercise libc stdio tests for EOF/error returns, buffering, stream orientation, alias availability, and large-file or wchar feature gates.
