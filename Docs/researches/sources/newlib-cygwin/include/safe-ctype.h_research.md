# Research: sources/newlib-cygwin/include/safe-ctype.h

## Purpose
Declares locale-independent, byte-safe character classification and case-conversion macros for compiler/binutils code. It avoids undefined behavior from passing signed `char` values to standard `<ctype.h>` macros.

## Important APIs/Data Structures
`_sch_istable[256]`, `_sch_toupper[256]`, and `_sch_tolower[256]` are extern lookup tables. Bit flags classify alpha, digit, whitespace, identifier, vertical space, and ISO basic characters. Public macros include `ISALPHA`, `ISDIGIT`, `ISIDST`, `IS_SPACE_OR_NUL`, `TOUPPER`, and `TOLOWER`.

## Control Flow
Each macro masks input with `0xff`, indexes the lookup table, and tests or maps the byte. When `SAFE_CTYPE_IGNORE` is not set, standard lowercase ctype names are poisoned to force use of safe macros.

## Dependencies
Requires the backing tables from the corresponding implementation object. It is intentionally independent from locale-sensitive libc ctype behavior.

## Integration Points
Used throughout parsers, lexers, assemblers, and command-line tools needing stable ASCII-like classification across host locales and char signedness.

## Risks
The macros classify bytes, not Unicode code points. Defining replacements for standard names can break headers included after this one if ordering is wrong. Table definitions must match the declared bit layout.

## Test/Build Signals
Tests should cover all 256 byte values, signed negative `char` inputs, locale changes, and identifier-space policy. Build failures involving `do_not_use_*` symbols indicate accidental standard ctype usage.
