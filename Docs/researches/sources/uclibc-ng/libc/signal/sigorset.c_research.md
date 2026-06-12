# Research: sources/uclibc-ng/libc/signal/sigorset.c

## Purpose
Implements the public `sigorset` helper, combining two `sigset_t` values with logical OR after validating all three pointers.

## Important APIs/Data Structures
`sigorset(sigset_t *dest, const sigset_t *left, const sigset_t *right)` returns `0`/`-1`; the actual bit operation is `__sigorset` from the private signal-set implementation.

## Control Flow
The function checks `dest`, `left`, `and right for NULL`, `reports EINVAL`, `then forwards to __sigorset with no side effects beyond writing dest`.

## Dependencies
Depends on `<signal.h>`, `<errno.h>`, `and <stddef.h>`.

## Integration Points
Complements `sigandset` and the low-level sigset operations emitted by `sigsetops.c`; exported as libc signal-set algebra.

## Risks
Risks center on pointer validation and matching the internal `sigset_t` word layout; aliasing `dest` with an operand must remain supported by `__sigorset`.

## Test/Build Signals
Build signal is successful libc/signal compilation; tests should cover disjoint, overlapping, empty/full sets, operand aliasing, and NULL `EINVAL`.
