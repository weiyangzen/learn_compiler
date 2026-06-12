# Research: sources/nasm/include/nctype.h

## Purpose
`nctype.h` provides NASM-specific character classification and lowercase conversion, avoiding locale-sensitive C library ctype behavior.

## Important APIs/Data Structures
- `nasm_ctype_init()` initializes classification tables.
- `nasm_tolower_tab[256]` and `nasm_tolower()` implement table-based lowercase conversion.
- `enum nasm_ctype` defines bit masks for space, alpha, digit, hex, identifier, number, quote, and related categories.
- Inline predicates include `nasm_isspace`, `nasm_isalpha`, `nasm_isdigit`, `nasm_isalnum`, `nasm_isxdigit`, `nasm_isidstart`, `nasm_isidchar`, `nasm_isnumstart`, `nasm_isnumchar`, and `nasm_isquote`.
- `nasm_hexval()` converts a hex digit to a numeric value.

## Control Flow
After table initialization, all classification helpers are constant-time table lookups. `nasm_ctype_tasm_mode()` currently performs no changes.

## Dependencies
It includes `compiler.h` for fixed-width types and booleans.

## Integration Points
`ndisasm.c` initializes the tables and uses `nasm_tolower()` for option parsing. Parser, preprocessor, tokenizer, and identifier helpers in `nasm.h` use these predicates.

## Risks
Forgetting to call `nasm_ctype_init()` before use can leave tables uninitialized. The character classes are NASM-language-specific, not C locale-specific, so callers should not substitute libc ctype functions.

## Test/Build Signals
Tests should verify identifier, numeric, quote, whitespace, and lowercase behavior across all byte values after initialization, including TASM mode even though it is currently a no-op.
