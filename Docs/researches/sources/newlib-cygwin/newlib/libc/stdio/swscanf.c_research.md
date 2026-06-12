# Research: sources/newlib-cygwin/newlib/libc/stdio/swscanf.c

## Purpose
Implements formatted scanning from wide-character strings.

## Important APIs/Data Structures
`swscanf` and `_swscanf_r`; delegates to `__ssvfwscanf_r`.

## Control Flow
The wrapper builds a wide string-backed `FILE` over the input, using `wcslen` for length, starts a `va_list`, invokes the wide string scanner, and returns assignments or EOF.

## Dependencies
Depends on `wchar.h`, stdarg, `local.h`, and wide vfscanf string-only support.

## Integration Points
Wide-character counterpart to `sscanf`, feeding the shared wide scanner from memory.

## Risks
Stream length and pointer arithmetic must use `wchar_t` units. Pushback and EOF behavior must not corrupt the const input string.

## Test/Build Signals
Runtime signals include wide literal matching, whitespace, scansets, numeric conversion, EOF, and assignment counts.

Additional research note: The wide string source is memory-backed, so the scanner must count and push back wide units without asking the OS for more input. Coverage should include non-ASCII wide characters in literals and scansets when the wider scanner supports them.
