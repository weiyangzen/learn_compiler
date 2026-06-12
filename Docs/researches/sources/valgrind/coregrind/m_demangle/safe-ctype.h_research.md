# Research: sources/valgrind/coregrind/m_demangle/safe-ctype.h

## Purpose
This header defines libiberty's safe replacement for `<ctype.h>` used by demangler parsers. It supplies locale-independent byte classification and case-conversion macros that work for all signed and unsigned char values.

## Important APIs/Data Structures
- Host charset constants: `HOST_CHARSET_UNKNOWN`, `HOST_CHARSET_ASCII`, and `HOST_CHARSET_EBCDIC`.
- Classification flags such as `_sch_isdigit`, `_sch_islower`, `_sch_isupper`, `_sch_isxdigit`, `_sch_isidst`, and combined classes.
- External tables: `_sch_istable`, `_sch_toupper`, and `_sch_tolower`.
- Public macros: `ISALPHA`, `ISALNUM`, `ISDIGIT`, `ISXDIGIT`, `ISIDNUM`, `ISIDST`, `IS_ISOBASIC`, `TOUPPER`, and `TOLOWER`.

## Control Flow
The header performs compile-time charset detection by checking character literal values. At runtime, all classification is a table lookup through `_sch_test(c, bit)`, masking the input to 8 bits. It also undefines and redefines lowercase `ctype.h` names to poison accidental use of locale-sensitive functions.

## Dependencies
- Requires the backing tables from `safe-ctype.c`.
- Designed to avoid active inclusion of system `<ctype.h>` in Valgrind's adapted copy.
- Used after `vg_libciface.h` in Valgrind demangler sources so `EOF` and libc compatibility are consistent.

## Integration Points
- Included by `d-demangle.c`, `rust-demangle.c`, `safe-ctype.c`, and other demangler code that parses symbol grammar.
- Prevents accidental standard `isalpha`/`isdigit` calls in files that include it, forcing use of uppercase safe macros.

## Risks
- The poisoning macros can break sources that include this header and later expect standard lowercase ctype names.
- Classification is byte-oriented, not Unicode-aware; higher-level demanglers must handle encoded Unicode explicitly.
- Charset detection assumptions must match Valgrind's supported build hosts.

## Test/Build Signals
- Build signals include successful inclusion order and no accidental lowercase ctype use after this header.
- Tests should validate classification stability under unusual locales and for negative `char` values.
- Parser tests with D/Rust identifiers and numeric encodings exercise the important macro paths.
