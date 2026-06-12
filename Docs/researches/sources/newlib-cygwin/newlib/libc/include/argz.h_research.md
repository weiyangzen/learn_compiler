# Research: sources/newlib-cygwin/newlib/libc/include/argz.h

## Purpose
This header declares GNU-style argz vector helpers for NUL-separated string vectors stored in a flat buffer.

## Important APIs/data structures
It declares `argz_create`, `argz_create_sep`, `argz_count`, `argz_extract`, `argz_stringify`, `argz_add`, `argz_add_sep`, `argz_append`, `argz_delete`, `argz_insert`, `argz_next`, and `argz_replace`. Error returns use `error_t`.

## Control flow
No code executes in the header. The declared APIs create, mutate, iterate, and stringify argz buffers by updating `char **argz` and `size_t *argz_len`.

## Dependencies
It includes `errno.h`, `sys/types.h`, and `_ansi.h`, and wraps declarations with `_BEGIN_STD_C`/`_END_STD_C`.

## Integration points
Implementations in libc provide these functions. `envz.h` builds a name/value environment-list API on the same flat-buffer style.

## Risks
All mutating functions can reallocate the buffer, so callers must use the updated pointer. The implementation assumes `sizeof(char) == 1`.

## Test/build signals
Tests should cover creation from argv and separators, insertion/deletion, replacement counts, empty buffers, and allocation failures.
