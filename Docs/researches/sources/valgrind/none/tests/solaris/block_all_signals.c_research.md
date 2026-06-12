# Research: sources/valgrind/none/tests/solaris/block_all_signals.c

## Purpose
Verifies that Valgrind retains control of synchronous signals even when user/libc signal masks appear to block all signals. The test forks and causes SIGSEGV in the child.

## Important APIs/Data Structures
Uses `fork`, `waitpid`, `WIFSIGNALED`, `WTERMSIG`, and assertions. No custom structs are defined.

## Control Flow
Parent forks. Child writes through NULL to cause SIGSEGV. Parent waits through EINTR, then prints `PASS` only if the child died from SIGSEGV; otherwise it prints detailed errors.

## Dependencies
Depends on assert, errno, stdio, stdlib, unistd, and sys/wait headers.

## Integration Points
Solaris-specific signal-mask regression checking Valgrind's synchronous signal interception during forked execution.

## Risks
The child intentionally crashes. If Valgrind or libc mask handling changes, the kernel may terminate differently. Output depends on wait status decoding.

## Test/Build Signals
Passing output is `PASS`. Other stderr lines identify unexpected child status or signal.
