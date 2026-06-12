# Research: sources/uclibc-ng/libc/signal/sigandset.c

## Purpose
Implements the public `sigandset` helper, combining two `sigset_t` values with logical AND after validating all three pointers.

## Important APIs/Data Structures
`sigandset(sigset_t *dest, const sigset_t *left, const sigset_t *right)` returns `0`/`-1`; the real bit operation is delegated to the internal `__sigandset` inline/export from signal headers.

## Control Flow
The function performs a NULL guard, sets `EINVAL` on invalid inputs, and otherwise calls `__sigandset` directly with no allocation or syscall.

## Dependencies
Depends on `<signal.h> for sigset_t and __sigandset`, `<errno.h> for __set_errno`, `and <stddef.h> for NULL`.

## Integration Points
Used by applications needing GNU/BSD-style set algebra; internally it follows the same hidden sigset primitive contract used by other signal-set wrappers.

## Risks
The main risk is ABI consistency with the inline `__sigandset` implementation and correct NULL handling; no signal-number validation is needed because both operands are complete sets.

## Test/Build Signals
Build coverage comes from compiling the signal libc objects with the active `sigset_t` layout; runtime tests should compare destination bits for empty, full, and overlapping signal sets plus NULL error paths.
