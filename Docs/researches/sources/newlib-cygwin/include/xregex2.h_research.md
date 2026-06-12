# Research: sources/newlib-cygwin/include/xregex2.h

## Purpose
Provides the GNU/glibc regex public declarations copied for local use. It defines syntax-bit controls, POSIX regex flags and errors, compiled-pattern state, match structures, and GNU/POSIX regex function prototypes.

## Important APIs/Data Structures
Types include `reg_syntax_t`, `regex_t`, `regoff_t`, `regmatch_t`, `struct re_pattern_buffer`, and `struct re_registers`. APIs include `re_set_syntax`, `re_compile_pattern`, `re_compile_fastmap`, `re_search`, `re_match`, `re_set_registers`, `regcomp`, `regexec`, `regerror`, and `regfree`.

## Control Flow
Clients set syntax, compile a pattern into `re_pattern_buffer`/`regex_t`, optionally build a fastmap, execute searches or matches, inspect register results, and free compiled state.

## Dependencies
Requires size-related definitions from system headers in normal configurations. It has VMS-specific size handling and compatibility macros for `restrict`.

## Integration Points
Included directly for GNU regex ABI, or through `xregex.h` for renamed symbols. It supports both GNU regex interfaces and POSIX-compatible regex calls.

## Risks
`regoff_t` is `int`, so very large strings can overflow offsets. The public pattern buffer exposes internal fields, making ABI layout stable but fragile. Syntax bits are dense and must stay synchronized with regex implementation tables.

## Test/Build Signals
Regex conformance tests should cover POSIX basic/extended modes, GNU syntax modes, fastmap behavior, submatch registers, error-code strings, newline/anchor flags, and large-pattern limits.
