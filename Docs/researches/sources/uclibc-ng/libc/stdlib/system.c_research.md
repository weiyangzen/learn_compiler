# Research: sources/uclibc-ng/libc/stdlib/system.c

## Purpose

`sources/uclibc-ng/libc/stdlib/system.c` implements the libc `system` command runner.

## Important APIs and Data Structures

Important APIs are `__libc_system`, `public alias system`, `fork/vfork`, `execl`, `waitpid`, signal masking/actions, cancellation cleanup, and locks/refcounts under native threads.

## Control Flow

The implementation checks shell availability for null commands, blocks or ignores signals around process creation, forks a child to execute the shell with `-c`, waits for completion, restores signal state, and handles thread cancellation cleanup.

## Dependencies

Direct dependencies: `<stdio.h>`, `<string.h>`, `<stddef.h>`, `<signal.h>`, `<unistd.h>`, `<sys/wait.h>`, `<stdlib.h>`, `<paths.h>`

## Integration Points

It integrates with process control, signals, pthread cancellation, and the public stdlib command-execution ABI.

## Risks

Risks include signal-state leaks, wait interruption handling, fork/vfork differences on no-MMU targets, cancellation races, and shell path assumptions.

## Test and Build Signals

Signals are tests for null command, command exit status, signal restoration, wait interruption, and threaded cancellation behavior.
