# Research: sources/uclibc-ng/libc/signal/sigisempty.c

## Purpose
Implements `sigisemptyset`, a GNU extension-style query that reports whether a signal set contains no signals.

## Important APIs/Data Structures
`sigisemptyset(const sigset_t *set)` validates the pointer and forwards to `__sigisemptyset`.

## Control Flow
The function sets `EINVAL` for NULL and otherwise returns the internal emptiness result directly.

## Dependencies
Depends on `<signal.h>`, `<errno.h>`, `and <stddef.h>`.

## Integration Points
Integrates with the same internal sigset operation family as `sigandset` and `sigorset`.

## Risks
The risk is minimal, but NULL behavior and exact return values matter for compatibility with glibc-like callers.

## Test/Build Signals
Tests should check fresh empty sets, sets with one signal, full sets, and NULL error handling.
