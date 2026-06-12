# Research: sources/newlib-cygwin/newlib/libc/posix/fnmatch.c

## Purpose
`fnmatch.c` implements POSIX filename pattern matching with support for wildcards, bracket expressions, pathname boundaries, leading-period rules, escaping, case folding, and leading-directory matching.

## Important APIs/data structures
The public API is `int fnmatch(const char *pattern, const char *string, int flags)`. Static helper `rangematch` evaluates bracket ranges and returns `RANGE_MATCH`, `RANGE_NOMATCH`, or `RANGE_ERROR`. The file uses flags such as `FNM_PATHNAME`, `FNM_PERIOD`, `FNM_NOESCAPE`, `FNM_CASEFOLD`, and `FNM_LEADING_DIR`.

## Control flow
`fnmatch` walks the pattern one token at a time. `?` consumes one allowed character, `*` collapses adjacent stars and either fast-matches at the end or recursively tries suffix positions, `[` delegates to `rangematch`, `\` optionally quotes the next character, and ordinary characters compare directly or case-folded. `rangematch` handles negation, escaped characters, ranges, pathname slash rejection, case folding, and collation-aware range comparison when collation tables are loaded.

## Dependencies
The source is excluded under `_NO_FNMATCH`. It includes ctype, fnmatch, string, stdio, and `collate.h`. It depends on `__collate_load_error` and `__collate_range_cmp` for locale-aware range semantics.

## Integration points
`glob.c` uses similar pattern semantics for pathname expansion, while applications call `fnmatch` directly. Collation state from `collate.c` affects bracket range behavior.

## Risks
The recursive `*` matching path can be expensive on adversarial patterns. Locale-sensitive ranges are subtle and can differ from byte ordering. Leading period and slash rules depend on exact flag combinations, so small changes can break POSIX compatibility.

## Test/build signals
Tests should cover literals, `?`, `*`, collapsed stars, bracket matches and negation, escaped metacharacters, pathname slash behavior, leading dots, case folding, leading-directory mode, malformed brackets, and collation-loaded ranges.
