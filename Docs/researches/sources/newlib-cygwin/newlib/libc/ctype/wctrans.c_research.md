# Research: sources/newlib-cygwin/newlib/libc/ctype/wctrans.c

## Purpose
This file implements lookup of named wide-character translation classes. It maps standard names such as `"tolower"` and `"toupper"` to internal `wctrans_t` selectors that are later consumed by `towctrans`.

## Important APIs/data structures
- `wctrans_t _wctrans_r(struct _reent *r, const char *c)` is the reentrant implementation.
- `wctrans_t wctrans(const char *c)` is the public wrapper when `_REENT_ONLY` is not defined.
- `WCT_TOLOWER` and `WCT_TOUPPER` are the recognized nonzero translation descriptors.
- `_REENT_ERRNO(r)` stores `EINVAL` in the caller's reentrancy structure for invalid names.

## Control flow
`_wctrans_r` compares the input string against `"tolower"` and `"toupper"` with `strcmp`. A match returns the corresponding selector. Any other string stores `EINVAL` in the supplied reentrancy object and returns `0`. The public `wctrans` wrapper simply calls `_wctrans_r(_REENT, c)`.

## Dependencies
The file includes `<_ansi.h>`, `<string.h>`, `<reent.h>`, `<wctype.h>`, `<errno.h>`, and `local.h`. It depends on string comparison, reentrant errno storage, public wide-character types, and local translation selector definitions.

## Integration points
This lookup function is the name-to-descriptor bridge for `towctrans` users. It also backs `wctrans_l.c`, which delegates to `wctrans` because the representation is locale-independent. The `_wctrans_r` form integrates with newlib's reentrant libc conventions.

## Risks
The function assumes `c` is a valid non-null string; passing a null pointer would reach `strcmp`. Only the two standard names are recognized, so extension names will fail with `EINVAL`. In `_REENT_ONLY` builds, the public wrapper is omitted and users must rely on reentrant entry points or other build-provided wrappers.

## Test/build signals
Tests should assert that `"tolower"` and `"toupper"` return nonzero distinct descriptors, invalid names return `0`, and invalid lookup sets reentrant `errno` to `EINVAL`. Build coverage should include `_REENT_ONLY` and normal configurations to confirm symbol exposure.
