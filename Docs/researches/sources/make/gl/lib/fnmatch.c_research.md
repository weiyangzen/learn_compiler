# Research: sources/make/gl/lib/fnmatch.c

## Purpose
Provides GNU/glibc-derived `fnmatch` implementation for systems where GNU Make cannot rely on a suitable libc version.

## Important APIs/data structures
Exports `fnmatch(pattern, string, flags)`.  Internal API is `internal_fnmatch`, with flag handling for `FNM_PATHNAME`/`FNM_FILE_NAME`, `FNM_NOESCAPE`, `FNM_PERIOD`, `FNM_LEADING_DIR`, and `FNM_CASEFOLD`.

## Control flow
The matcher walks pattern and string character-by-character, dispatching on `?`, `*`, backslash, bracket expressions, and literals.  `*` recursively tries suffix matches; bracket expressions handle negation, ranges, POSIX character classes, escaping, and leading-period/slash restrictions.

## Dependencies
Depends on `config.h`, `fnmatch.h`, ctype/string/stdlib headers, optional wchar/wctype support, `getenv("POSIXLY_CORRECT")`, and feature macros from configure.

## Integration points
Used by GNU Make's archive globbing and by the vendored `glob.c` implementation when system support is insufficient.

## Risks
Pattern matching has many edge cases: unterminated brackets, escaped trailing backslashes, locale character classes, leading dots, and slash matching.  Recursive `*` matching can be expensive on adversarial patterns.

## Test/build signals
Compilation with generated `lib/fnmatch.h` is the first signal.  Test coverage should include wildcard, bracket, escape, case-folding, leading-directory, leading-period, and pathname-separator cases.
