# Research: sources/uclibc-ng/libc/stdio/fgetwc.c

## Purpose
Implements `fgetwc`, `getwc`, and unlocked wide-character input.

## Important APIs/Data Structures
`fgetwc_unlocked(FILE *stream)` returns `wint_t` or `WEOF`; thread builds wrap it for locked `fgetwc`/`getwc`.

## Control Flow
It transitions to wide reading, serves ungot wide chars, temporarily creates a 1-byte buffer for unbuffered streams, decodes buffered bytes with `mbrtowc`, refills on incomplete sequences, tracks consumed byte width, and sets error on invalid or partial EOF sequences.

## Dependencies
Depends on `_stdio.h`, `wchar/mbstate support`, `_rfill.c`, and transition helpers.

## Integration Points
Primary wide input primitive used by `fgetws` and wide scanf code.

## Risks
Stateful multibyte handling, ungetwc width tracking, and temporary buffer munging are high-risk.

## Test/Build Signals
Tests should cover ASCII and multibyte input, incomplete sequences across refills, invalid encodings, ungetwc interaction, EOF, and locked/unlocked aliases.
