# Research: sources/uclibc-ng/include/fnmatch.h

## Purpose
`fnmatch.h` declares shell-style filename pattern matching. It defines the standard flag bits used to control wildcard, slash, escape, dotfile, case, and extended-pattern behavior.

## Important APIs/data structures
The only API is `fnmatch(const char *pattern`, `const char *name`, `int flags). Standard flags include FNM_PATHNAME`, `FNM_NOESCAPE`, `and FNM_PERIOD; GNU/BSD extensions include FNM_FILE_NAME`, `FNM_LEADING_DIR`, `FNM_CASEFOLD`, `and FNM_EXTMATCH. Return constants are FNM_NOMATCH and`, `under _XOPEN_SOURCE`, `FNM_NOSYS`.

## Control flow
The header undefines potentially preexisting flag macros, redefines the supported bit layout, and declares `fnmatch`. The implementation will evaluate a pattern against a name and return zero on match or `FNM_NOMATCH` when no match occurs.

## Dependencies
This header uses direct C++ `extern "C" guards rather than including <features.h>. It uses feature-test macros directly`, `especially _POSIX_C_SOURCE`, `_GNU_SOURCE`, `and _XOPEN_SOURCE. libc_hidden_proto(fnmatch)` relies on libc cdefs being available through surrounding build context.

## Integration points
It is used by globbing, shell-like utilities, filesystem filters, package managers, and tests that compare POSIX/GNU pattern behavior. `glob.h` implementations often share matching semantics with this API.

## Risks
Feature gating is direct and differs from headers that use `__USE_*` macros. Extended matching and case folding are compatibility-sensitive. The comment says `FNM_NOSYS` is defined for conformance but should never be returned by this implementation.

## Test/build signals
Compile tests should include strict POSIX, X/Open, and GNU modes. Runtime tests should cover slash matching, escaped metacharacters, leading dot handling, leading-directory acceptance, case folding, and extended matching when enabled.
