# Research: sources/uclibc-ng/libc/misc/fnmatch/fnmatch_loop.c

## Purpose
`fnmatch_loop.c` is the macro-parametrized core matcher used by uClibc/glibc-style `fnmatch` implementations. It is included with different character-width macros to implement byte and wide-character pattern matching.

## Important APIs/Data Structures
- `FCT(pattern, string, string_end, no_leading_period, flags)` is the recursive matcher for ordinary pattern syntax.
- `EXT(opt`, `pattern`, `string`, `string_end`, `no_leading_period`, `flags) handles extended shell patterns such as ?(...)`, `*(...)`, `+(...)`, `@(...)`, `and !(...) when FNM_EXTMATCH` is enabled.
- `END(patternp)` finds the end of an extended pattern while skipping bracket expressions and nested extglob groups.
- Macro parameters include `CHAR`, `UCHAR`, `INT`, `FOLD`, `MEMCHR`, `MEMPCPY`, `STRLEN`, `STRCAT`, `L`, `BTOWC`, and locale/classification helpers.
- Pattern features include `?`, `*`, `backslash escaping`, `bracket expressions`, `POSIX character classes`, `ranges`, `collating symbols`, `equivalence classes`, `slash handling`, `leading-period rules`, `and FNM_LEADING_DIR`.

## Control Flow
The matcher walks the pattern one token at a time and compares against the current input pointer. Literal and escaped characters consume exactly one input character. `?` consumes one non-slash, non-forbidden-leading-period character. `*` collapses adjacent wildcards, computes the next viable search boundary, and recursively retries the remainder of the pattern. Bracket expressions parse negation, character classes, escaped characters, ranges, and libc collation metadata before deciding whether the current input character matches. Extended patterns are parsed into alternatives on the stack and recursively combined with the rest of the pattern according to the extglob operator semantics.

## Dependencies
- `fnmatch.h` flag definitions supplied by the includer.
- Locale/collation macros and tables when `_LIBC` is set.
- Ctype and wide-character helpers selected by byte or wide-character instantiation.
- Environment variable `POSIXLY_CORRECT` for `^` bracket-negation behavior.
- Stack allocation via `alloca` in extended pattern parsing.

## Integration Points
- Used by `fnmatch` and indirectly by glob directory matching in the listed glob sources.
- Implements filesystem-sensitive matching semantics through `FNM_FILE_NAME`, `FNM_PERIOD`, `and FNM_LEADING_DIR`.
- Shares one algorithm across character widths by relying on includer-defined macros rather than public symbols in this file.

## Risks
- Recursive matching for `*` and extglob alternatives can be expensive on adversarial patterns.
- Bracket parsing is dense and locale-dependent; small mistakes can change POSIX compatibility or make malformed patterns match incorrectly.
- Stack allocation in `EXT` scales with pattern length and nesting.
- Leading-period and slash rules must be preserved across recursive calls or glob can expose hidden files unexpectedly.
- The file undefines its macro interface at the end, so includer ordering is important.

## Test/Build Signals
- Tests should cover literals, escapes, `?`, `*`, `bracket classes`, `ranges`, `malformed brackets`, `FNM_PATHNAME/FNM_FILE_NAME`, `FNM_PERIOD`, `FNM_NOESCAPE`, `FNM_LEADING_DIR`, `and FNM_EXTMATCH`.
- Locale-enabled builds should exercise collation/equivalence/class behavior, while non-libc builds should use plain value ranges.
- Both byte and wide-character instantiations should compile cleanly because the file has no standalone public entry point.
