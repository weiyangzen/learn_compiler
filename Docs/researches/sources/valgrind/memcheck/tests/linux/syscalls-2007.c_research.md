# Research: sources/valgrind/memcheck/tests/linux/syscalls-2007.c

## Purpose
Covers several Linux syscalls introduced around 2006-2007: `epoll_pwait`, `utimensat`, `eventfd`, `timerfd`, `signalfd`, and `ppoll`.

## Important APIs/data structures
Uses feature-gated `signalfd`, `eventfd`, `eventfd_read`, `ppoll`, `utimensat`, `epoll_create`, `epoll_pwait`, `sigset_t`, `pollfd`, `timespec`, and `epoll_event`.

## Control flow
Conditional blocks run only when the configured APIs exist. The test sets signal masks, creates signalfd/eventfd descriptors, polls them, updates timestamps on a temporary file, and invokes `epoll_pwait` both with a signal mask and with a null mask.

## Dependencies
Relies on `../../config.h` feature macros and Linux headers for the selected syscalls.

## Integration points
Serves as a broad smoke test for Valgrind syscall wrappers added for contemporary Linux kernel APIs.

## Risks
Many sections compile out depending on platform capabilities. Descriptor cleanup is minimal because the test is short-lived.

## Test/build signals
The program returns zero if the enabled syscalls do not fail in a way checked by the code; Memcheck should not flag valid argument structures as invalid.
