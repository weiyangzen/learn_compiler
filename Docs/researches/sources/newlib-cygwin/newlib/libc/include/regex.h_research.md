# Research: sources/newlib-cygwin/newlib/libc/include/regex.h

## Purpose
This header declares POSIX regular expression compilation, execution, error reporting, and cleanup APIs.

## Important APIs/data structures
It defines `regex_t` with fields for match count, implementation guts pointer, flags, and optional start/end offsets. `regmatch_t` stores `rm_so` and `rm_eo`. It defines compile flags such as `REG_EXTENDED`, `REG_ICASE`, `REG_NOSUB`, execution flags such as `REG_NOTBOL` and `REG_NOTEOL`, and error codes such as `REG_NOMATCH`, `REG_BADPAT`, and `REG_ESPACE`.

## Control flow
Feature and compatibility macros select available flags, but the main API declarations are unconditional inside the include guard and C linkage region.

## Dependencies
It includes `<sys/cdefs.h>` and `<sys/_types.h>` for C linkage and `_off_t`; `regoff_t` is typedefed from `_off_t`.

## Integration points
Text-processing code uses `regcomp`, `regexec`, `regerror`, and `regfree`. The opaque `struct re_guts *` links compiled regex state to the implementation.

## Risks
`regex_t` layout is public enough that ABI compatibility matters, even though internals are opaque. Flag semantics must stay synchronized with the regex engine implementation.

## Test/build signals
Regex tests should cover basic and extended syntax, submatch offsets, error messages, newline behavior, case folding, and `REG_NOSUB`.
