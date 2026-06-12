# Research: sources/newlib-cygwin/winsup/cygwin/regex/regcomp.c

## Purpose

`regex/regcomp.c` compiles POSIX basic and extended regular expressions into the internal strip program consumed by `regexec.c` and `engine.c`. It also builds character sets, records subexpression metadata, detects back references, and computes search accelerators.

## Important APIs/Data Structures

Public APIs are `regcomp(regex_t *preg, const char *pattern, int cflags)` and, when enabled, compatibility `freebsd12_regcomp`.

Important internal structures are `struct parse`, `struct branchc`, `struct re_guts`, `cset`, and strip operators (`sop`) from `regex2.h`. The parser uses macros such as `PEEK`, `GETNEXT`, `EMIT`, `INSERT`, `AHEAD`, and `SETERROR` to scan the pattern and emit strip instructions.

## Control Flow

`regcomp_internal` validates flags, determines pattern length using `REG_PEND` when requested, allocates `re_guts` and the initial strip buffer, initializes parser mode for BRE or ERE, emits an initial `OEND`, parses either a literal string or full regex, emits a final `OEND`, then finalizes the compiled program.

Finalization compacts the strip with `stripsnug`, finds required literal substrings with `findmust`, computes Boyer-Moore jump tables for useful must strings, counts plus nesting, fills `regex_t`, and calls `regfree` on parse error.

The parser is split into functions for ERE atoms, BRE pre/post parsing, branches, counted repetitions, bracket expressions, named character classes, collating symbols, ordinary characters, case-folded insertion, strip duplication, and dynamic strip growth.

## Dependencies

This file depends on public regex definitions, `regex2.h`, `utils.h`, `cname.h`, locale and wide-character classification functions, memory allocation, and `regfree` for cleanup on failure. In `LIBREGEX` mode it enables GNU-like extensions unless `REG_POSIX` is set.

## Integration Points

`regcomp` produces the `regex_t`/`re_guts` consumed by `regexec` and freed by `regfree`. Error codes returned here are rendered by `regerror`. Character-set construction integrates bracket syntax with `engine.c`'s `CHIN` checks.

## Risks

The compiler must avoid integer overflow when sizing strip buffers; this file explicitly caps huge pattern lengths. Escape semantics differ between POSIX, GNU-extension, and legacy compatibility modes. Locale-sensitive bracket ranges and case folding can produce surprising results. Generated strip offsets must remain consistent for forward and backward execution.

## Test/Build Signals

Tests should cover BRE and ERE syntax, invalid patterns and error codes, `REG_EXTENDED`, `REG_ICASE`, `REG_NEWLINE`, `REG_NOSPEC`, `REG_PEND`, bracket classes and named characters, counted repeats, alternation, subexpression counts, back references, large patterns near allocation growth boundaries, and `regfree` cleanup after failed compilation.
