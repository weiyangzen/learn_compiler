# Research: sources/newlib-cygwin/newlib/libc/posix/regexec.c

## Purpose
`regexec.c` implements the public POSIX `regexec` matcher wrapper and instantiates the shared regex engine for small and large state representations.

## Important APIs/data structures
The public API is `int regexec(const regex_t *preg, const char *string, size_t nmatch, regmatch_t pmatch[], int eflags)`. It includes `engine.c` twice: once with `states` as a machine-word bitset and `SNAMES` to produce `smatcher`, and once with `states` as a byte vector and `LNAMES` to produce `lmatcher`.

## Control flow
At compile time, macro definitions create two matcher implementations. At runtime, `regexec` validates the magic values in `regex_t` and `re_guts`, filters execution flags unless `REDEBUG` is enabled, and chooses the small matcher when the number of states fits in one word and `REG_LARGE` is not requested; otherwise it chooses the large matcher.

## Dependencies
The file is excluded under `_NO_REGEX`. It includes regex, ctype, limits, stdlib, string, `utils.h`, `regex2.h`, and macro-includes `engine.c`. It depends on compiled `re_guts` objects from `regcomp.c`.

## Integration points
`regexec` is the execution counterpart to `regcomp`. It uses the opcode and optimization data in `regex2.h` and delegates actual matching to the macro-instantiated engine.

## Risks
Macro inclusion of `engine.c` is fragile; every state macro must match the representation. Large-state allocation failures must return `REG_ESPACE`. Flag filtering must preserve required public behavior for `REG_NOTBOL`, `REG_NOTEOL`, and `REG_STARTEND`.

## Test/build signals
Tests should run compiled regexes through both small and large state paths, including `REG_STARTEND`, no-submatch mode, submatch arrays, anchors, newline behavior, and invalid compiled objects. Build signals include successful duplicate inclusion of `engine.c` without symbol conflicts.
