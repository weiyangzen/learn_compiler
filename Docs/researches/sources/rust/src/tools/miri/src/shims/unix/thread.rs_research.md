# Research: sources/rust/src/tools/miri/src/shims/unix/thread.rs

## Purpose

This file implements shared Unix pthread threading helpers for Miri: creating, joining, detaching, identifying, naming, and yielding threads.

## Important APIs and Data Structures

- `ThreadNameResult` reports cross-platform thread-name helper outcomes: `Ok`, `NameTooLong`, or `ThreadNotFound`.
- `pthread_create` starts a regular Miri thread using a C non-unwinding ABI and writes the pthread id into the caller-provided `pthread_t`.
- `pthread_join` joins a thread, currently only with `retval == NULL`.
- `pthread_detach` detaches a joinable thread.
- `pthread_self` returns the active Miri thread id encoded as target `pthread_t`.
- `pthread_setname_np` and `pthread_getname_np` are platform-neutral helpers parameterized by maximum length and truncation policy.
- `sched_yield` yields the active Miri thread to the scheduler.

## Control Flow

`pthread_create` dereferences the output pthread location, reads the start function pointer and argument, and calls `start_regular_thread` with the target pointer layout. `pthread_join` rejects non-null return-value storage as unsupported, maps the target pthread id to a live or terminated Miri thread id, writes `ESRCH` for invalid ids, and otherwise delegates to exclusive join. `pthread_detach` follows the same id mapping and returns `ESRCH` for invalid ids before detaching. Naming helpers map `pthread_t` to a Miri thread id, read or write C strings, enforce maximum lengths, optionally truncate, and return structured results so target-specific routers can choose error codes.

## Dependencies

The file depends on Miri's thread table, thread id conversion, scheduler, join/detach APIs, C-string memory helpers, target `pthread_t` layout, `ExternAbi::C`, and `ThreadLookupError` for terminated versus invalid thread ids.

## Integration Points

Unix foreign item dispatch calls these methods for pthread lifecycle functions. Target-specific modules such as macOS and Solarish use the generic thread-name helpers with platform-specific maximum lengths, truncation behavior, and error-code mapping. The Linux-like syscall shim uses related Unix environment/thread support for `SYS_gettid`, while this file supplies `pthread_self`.

## Risks

`pthread_join` does not support retrieving the thread routine's return value, so callers must pass `NULL` or receive an unsupported diagnostic. Thread name fallback is `"<unnamed>"` rather than the program name. Platform differences are not handled here directly; callers must pass correct truncation and length policy. Incorrect pthread id sizing would break conversion on targets with unusual `pthread_t` layouts.

## Test and Build Signals

Build signals are successful Unix Miri compilation with thread helpers in scope. Runtime signals include pthread create/join/detach tests, invalid id returning `ESRCH`, joining terminated threads, `pthread_self` round trips, target-specific thread name set/get tests for truncation and too-long errors, and scheduler progress under `sched_yield`.
