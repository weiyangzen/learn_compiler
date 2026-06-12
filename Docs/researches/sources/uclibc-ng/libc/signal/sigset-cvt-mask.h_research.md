# Research: sources/uclibc-ng/libc/signal/sigset-cvt-mask.h

## Purpose
Provides inline conversion between legacy integer signal masks and modern `sigset_t` storage.

## Important APIs/Data Structures
`sigset_set_old_mask(sigset_t *set, int mask)` clears high words and stores the low word; `sigset_get_old_mask(const sigset_t *set)` returns the low word.

## Control Flow
The setter zeroes extra words depending on `_SIGSET_NWORDS`, then assigns `set->__val[0]`; the getter casts the first word to `unsigned int`.

## Dependencies
Depends on `<string.h>` and the `sigset_t` layout exposed by `<signal.h>` in including files.

## Integration Points
Included by `sigblock.c`, `sigsetmask.c`, `and sigpause.c` for deprecated mask APIs.

## Risks
Assumes Linux/uClibc `sigset_t` has `__val` words and that old APIs intentionally ignore signals outside the low word.

## Test/Build Signals
Build validation is architecture-sensitive; tests should round-trip low-word masks and confirm high words are cleared.
