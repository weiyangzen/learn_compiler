# Research: sources/newlib-cygwin/include/fnmatch.h

## Purpose
Declares the GNU/POSIX `fnmatch` filename-pattern matching API and its flag constants for portability in projects that cannot rely on a system header.

## Important APIs/Data Structures
Flags include `FNM_PATHNAME`, `FNM_NOESCAPE`, `FNM_PERIOD`, and GNU extensions `FNM_FILE_NAME`, `FNM_LEADING_DIR`, and `FNM_CASEFOLD` when enabled. `FNM_NOMATCH` is the non-match result. The API is `int fnmatch(const char *pattern, const char *string, int flags)`, with `__P` compatibility for old C compilers.

## Control Flow
The header only declares the interface. Runtime matching occurs in the implementation: callers pass a pattern, candidate string, and bitwise flags, then test for zero success or `FNM_NOMATCH`.

## Dependencies
No external project headers are required. It uses C/C++ linkage guards and conditionals around POSIX/GNU feature visibility.

## Integration Points
Used by file selection, glob-like filters, archive utilities, testsuites, and build tools that need shell-style wildcard matching.

## Risks
GNU extension visibility depends on feature macros. Case-folding and slash/dot matching semantics are flag-sensitive and can cause security or filtering mistakes if callers pick the wrong flags.

## Test/Build Signals
Signals include clean inclusion with C and C++, pattern-matching tests for `*`, `?`, bracket expressions, escaping, leading dots, path separators, leading-dir handling, and case-folding behavior.
