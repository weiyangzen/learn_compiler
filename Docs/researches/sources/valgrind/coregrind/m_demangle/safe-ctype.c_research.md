# Research: sources/valgrind/coregrind/m_demangle/safe-ctype.c

## Purpose
This file provides the lookup tables backing libiberty's locale-independent `safe-ctype` macros. It classifies all 256 byte values and supplies upper/lowercase translation tables for deterministic demangler parsing.

## Important APIs/Data Structures
- `const unsigned short _sch_istable[256]` maps byte values to classification bitmasks.
- `const unsigned char _sch_tolower[256]` maps byte values to lowercase equivalents.
- `const unsigned char _sch_toupper[256]` maps byte values to uppercase equivalents.
- Local classification aliases such as `L`, `XL`, `U`, `XU`, `D`, `P`, `_`, `C`, `Z`, `M`, `V`, `T`, and `S` make the table definition compact.

## Control Flow
There is no dynamic control flow beyond compile-time selection. The file checks that `EOF` is `-1`, includes Valgrind compatibility and the header, then defines ASCII tables when `HOST_CHARSET == HOST_CHARSET_ASCII`. Non-ASCII/EBCDIC alternatives are guarded by the header's charset detection.

## Dependencies
- Includes `vg_libciface.h` and `safe-ctype.h`.
- Relies on `EOF` being defined as `-1` by `vg_libciface.h`.
- Classification flags come from the enum in `safe-ctype.h`.

## Integration Points
- Used by D and Rust demanglers, and other libiberty-derived parsers, through macros like `ISDIGIT`, `ISALPHA`, `ISXDIGIT`, and `ISPRINT`.
- Replaces locale-sensitive `<ctype.h>` behavior so mangled-name parsing is stable in Valgrind regardless of process locale.

## Risks
- Incorrect table entries directly affect parser acceptance/rejection and literal escaping.
- The file is mostly ASCII-oriented in this Valgrind copy; unsupported host character sets would fail at compile-time or behave unexpectedly.
- Consumers must pass byte-like values; the header masks with `0xff`, but semantic expectations are still byte-based.

## Test/Build Signals
- Build signal: successful compilation with `HOST_CHARSET_ASCII` in Valgrind's supported hosts.
- Tests should compare classifications for digits, hex digits, letters, underscore, punctuation, whitespace, NUL, and high-bit bytes.
- Demangler tests involving identifiers and escaped strings indirectly validate these tables.
