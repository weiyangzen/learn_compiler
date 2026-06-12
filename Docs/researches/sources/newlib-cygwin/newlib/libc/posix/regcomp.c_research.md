# Research: sources/newlib-cygwin/newlib/libc/posix/regcomp.c

## Purpose
`regcomp.c` implements POSIX regular-expression compilation for the Henry Spencer regex engine. It parses basic or extended regex syntax into the internal strip representation consumed by `regexec.c`.

## Important APIs/data structures
The public API is `int regcomp(regex_t *preg, const char *pattern, int cflags)`. Central private structures include `struct parse`, `struct re_guts` from `regex2.h`, strip opcodes, and character sets (`cset`). Parser helpers include `p_ere`, `p_ere_exp`, `p_bre`, `p_simp_re`, `p_bracket`, `p_b_term`, `p_b_cclass`, `p_b_eclass`, `p_b_symbol`, `repeat`, `allocset`, `freezeset`, `categorize`, `findmust`, `computejumps`, and `computematchjumps`.

## Control flow
`regcomp` allocates and initializes a `re_guts`, sets parse state, emits initial/final strip markers, dispatches to ERE or BRE parsing based on flags, validates errors, compacts the strip, categorizes character sets, finds required literal substrings, computes Boyer-Moore jump tables, records subexpression and backreference metadata, and stores the compiled guts in `regex_t`. The parser recursively handles alternation, concatenation, grouping, repetition counts, bracket expressions, escapes, anchors, and case-insensitive variants.

## Dependencies
The file is excluded under `_NO_REGEX`. It includes regex, ctype, limits, stdlib, string, `collate.h`, `utils.h`, `regex2.h`, `cclass.h`, and `cname.h`. It depends on memory allocation, locale/collation helpers, and the opcode definitions shared with `regexec.c` and `regfree.c`.

## Integration points
Compiled objects are executed by `regexec.c`, freed by `regfree.c`, and diagnosed by `regerror.c`. Character class and name tables are included from private headers, while collation helpers influence bracket and range compilation.

## Risks
Regex parsing has many edge cases: empty expressions, nested repeats, invalid ranges, backreferences, and bounded repetition all need exact POSIX error codes. Memory ownership is complex across strips, csets, bit vectors, literal optimization strings, and jump tables. The required-literal optimization must remain conservative to avoid false no-matches.

## Test/build signals
Regex test suites should cover BRE and ERE syntax, submatches, backreferences, bracket classes/names, collating elements, `REG_ICASE`, `REG_NEWLINE`, invalid pattern errors, large patterns, out-of-memory paths, and matching interoperability with `regexec` and `regfree`.
