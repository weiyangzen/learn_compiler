# Research: sources/nasm/nasmlib/string.c

## Purpose
Provides NASM string comparison, token splitting, whitespace trimming, and option/value parsing helpers.

## Important APIs/Data Structures
Exports fallback `nasm_stricmp`, `nasm_strnicmp`, `nasm_memicmp`, fallback `nasm_strsep`, `nasm_skip_spaces`, `nasm_skip_word`, `nasm_zap_spaces_fwd`, `nasm_zap_spaces_rev`, `nasm_trim_spaces`, `nasm_get_word`, and `nasm_opt_val`.

## Control Flow
Comparison routines lower bytes through NASM tables. Whitespace helpers scan or overwrite in place. `nasm_get_word` extracts a NUL-terminated word and tail; `nasm_opt_val` accepts `opt=val`, `opt = val`, and edge cases for missing option/value.

## Dependencies
Depends on `compiler.h`, `nasmlib.h`, and `nctype.h`; correct case/space behavior depends on initialized NASM ctype tables.

## Integration Points
Used by command parsing, backend directive parsing, symbol special handling, and general case-insensitive comparisons.

## Risks
Several helpers mutate caller buffers. `nasm_trim_spaces` only trims the first word span, not arbitrary multi-word strings.

## Test/Build Signals
Tests should include mixed-case comparisons, embedded NUL memory comparisons, delimiter splitting, in-place trimming, and option parsing with spaces around `=`.
