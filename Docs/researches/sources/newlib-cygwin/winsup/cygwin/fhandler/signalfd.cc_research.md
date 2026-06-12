# Research: sources/newlib-cygwin/winsup/cygwin/fhandler/signalfd.cc

## Purpose

This file implements Cygwin's anonymous `signalfd` file handler. It exposes selected pending signals through a file descriptor that can be read for `struct signalfd_siginfo` records and polled by select-like code.

## Important APIs and Data Structures

- `fhandler_signalfd::signalfd(const sigset_t *mask, int flags)` stores the signal mask, removes `SIGKILL` and `SIGSTOP`, applies `SFD_NONBLOCK` and `SFD_CLOEXEC`, and initializes no-handle file identity.
- `fhandler_signalfd::read(void *ptr, size_t& len)` consumes pending signals via `sigwait_common` and serializes them into `struct signalfd_siginfo`.
- `copy_siginfo_to_signalfd` maps Cygwin `siginfo_t` fields into the Linux-compatible signalfd record layout.
- `fhandler_signalfd::poll()` checks pending signals with `sig_send(myself, __SIGPENDING, &_my_tls)`.
- The handler state is the stored `sigset` plus inherited `fhandler_base` flags such as nonblocking and close-on-exec.

## Control Flow

The setup function copies the caller mask inside a structured exception block, masks out uncatchable signals, and assigns anonymous inode metadata when the handler is first initialized. Reads require space for at least one `signalfd_siginfo`; otherwise they fail with `EINVAL`. A blocking read waits for one signal, while subsequent entries in the same read are collected by polling with a zero timeout. Nonblocking reads always poll. If a signal wait fails after at least one record was filled, the read returns the completed records rather than failing the whole call.

Writes always fail with `EINVAL`. Poll checks the current pending mask and returns readiness when any pending signal intersects the signalfd mask.

## Dependencies

The handler depends on Cygwin signal internals from `sigproc.h`, process identity from `pinfo.h`, descriptor and heap context from `dtable.h` and `cygheap.h`, and public signal/signalfd declarations from `<cygwin/signal.h>` and `<sys/signalfd.h>`. It relies on `sigwait_common`, `sig_send`, `_my_tls`, and `myself`.

## Integration Points

The descriptor presents itself in `/proc/self/fd` as `anon_inode:[signalfd]`. It integrates with Cygwin `select` through `poll()`, with fstat through base fhandler metadata plus `FH_SIGNALFD`, and with POSIX signal masking through `sigwait_common`. It follows Linux signalfd semantics closely enough for applications expecting fixed-size records.

## Risks

The read path preserves the old errno only after successful record collection; failure paths before that may leave errno from signal internals. Signal field mapping is partial by design, with fields such as fd, band, and trap number filled with fixed defaults. Correctness depends on `sigwait_common` matching signalfd consumption semantics, especially for queued signal values and nonblocking behavior. User-buffer faults are handled only around record copy, so tests must validate pointer safety.

## Test and Build Signals

Build coverage should verify `struct signalfd_siginfo` layout availability and Cygwin signal helper declarations. Runtime tests should cover mask setup, `SIGKILL`/`SIGSTOP` exclusion, blocking and nonblocking reads, short-buffer `EINVAL`, close-on-exec flag propagation, poll readiness before and after signal delivery, multi-record reads, and write rejection.
