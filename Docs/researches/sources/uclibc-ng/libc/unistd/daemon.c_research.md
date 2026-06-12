# Research: sources/uclibc-ng/libc/unistd/daemon.c

## Purpose

Implements BSD `daemon`, detaching the calling process from its controlling terminal and optionally changing directory and file descriptors.

## Important APIs/Data Structures

Uses `fork`, `_exit`, `setsid`, `chdir`, `open`, `dup2`, `close`, `_PATH_DEVNULL`, and stat helpers for `/dev/null` validation in some configurations.

## Control Flow

The function forks and makes the parent exit, creates a new session, optionally changes to `/`, and optionally redirects standard descriptors to `/dev/null`.

## Dependencies

Depends on standard POSIX process/file APIs, `<paths.h>`, `<signal.h>`, `<not-cancel.h>`, `<sys/stat.h>`, `<sys/syscall.h>`, and `<sched.h>`.

## Integration Points

Integrated with daemonizing applications and libc process/session primitives.

## Risks

Failure cleanup is subtle: parent/child paths, fd redirection, and `/dev/null` validation must preserve errno expectations.

## Test/Build Signals

Signals are runtime daemon tests in a controlled subprocess checking session id, cwd behavior, fd redirection, and failure paths.
