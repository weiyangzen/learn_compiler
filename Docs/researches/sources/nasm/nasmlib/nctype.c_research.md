# Research: sources/nasm/nasmlib/nctype.c

## Purpose
Initializes NASM-specific character classification and lowercase lookup tables.

## Important APIs/Data Structures
Defines `nasm_tolower_tab[256]`, `nasm_ctype_tab[256]`, and exports `nasm_ctype_init`. Character flags include control, ASCII, space, digit, hex, identifier, quote, and NASM-specific symbol roles.

## Control Flow
`nasm_ctype_init` fills lowercase mappings with `tolower`, then classifies every byte with C `ctype` functions and adjusts NASM identifier/syntax characters such as `$`, `_`, `.`, `@`, `?`, quotes, and `-`.

## Dependencies
Depends on `nctype.h`, `<ctype.h>`, and optional feature macros for `iscntrl`/`isascii`.

## Integration Points
Used by lexer, number parser, string helpers, and case-insensitive hashes through macros like `nasm_tolower`, `nasm_isspace`, and `nasm_isalnum`.

## Risks
C `ctype` functions are locale-sensitive unless the process locale is controlled. Non-ASCII bytes with no punctuation classification may be treated as identifier starts.

## Test/Build Signals
Tests should verify ASCII classification, NASM identifier characters, and lowercasing before any parser or hash code uses the tables.
