# Research: sources/newlib-cygwin/winsup/cygwin/regex/regexec.c

## Purpose

`regex/regexec.c` implements the POSIX `regexec` API and selects the appropriate compiled matcher variant. It includes `engine.c` multiple times to generate small-state, large-state, and multibyte regex engines.

## Important APIs/Data Structures

The public API is `regexec(const regex_t *preg, const char *string, size_t nmatch, regmatch_t pmatch[], int eflags)`.

Important local machinery includes the small representation using a single `long`, the large representation using allocated byte vectors, and the multibyte representation. Macros such as `CLEAR`, `SET1`, `ISSET`, `ASSIGN`, `FWD`, and `BACK` define how `engine.c` manipulates state sets for each generated matcher.

## Control Flow

The file first defines the small state macros and includes `engine.c`, producing `smatcher` and related static functions under renamed identifiers. It then undefines and redefines the state macros for the large representation and includes `engine.c` again, producing `lmatcher`. A third inclusion enables multibyte conversion through `xmbrtowc` and produces `mmatcher`.

At runtime `regexec` validates `regex_t` and `re_guts` magic values, strips unsupported execution flags outside debug builds, and dispatches to `mmatcher` when `MB_CUR_MAX > 1`, to `smatcher` when the compiled NFA fits in one machine word and `REG_LARGE` is not requested, or to `lmatcher` otherwise.

## Dependencies

This file depends on `utils.h`, `regex2.h`, `engine.c`, multibyte conversion helpers, C memory functions, and public regex flags. It depends on `regcomp.c` having filled `preg->re_g` with a valid `re_guts` strip and magic values.

## Integration Points

`regexec` is the public execution boundary for compiled regexes. It connects caller flags such as `REG_NOTBOL`, `REG_NOTEOL`, and `REG_STARTEND` to the lower-level engine and chooses performance-oriented representations based on compiled state count and locale.

## Risks

Because `engine.c` is included repeatedly, macro hygiene is critical. The small matcher only works when `g->nstates` fits in the bits of `states1`; dispatch must preserve that invariant. Large-state allocation failure is reported by generated engine code. Multibyte dispatch depends on the current locale at execution time, not necessarily compile time.

## Test/Build Signals

Tests should execute the same patterns under single-byte and multibyte locales, force `REG_LARGE`, cover invalid magic values, `REG_STARTEND`, anchors with `REG_NOTBOL`/`REG_NOTEOL`, submatches, no-sub matches, and large expressions exceeding one-word state capacity. Build coverage must ensure all three inclusions of `engine.c` compile without symbol collisions.
