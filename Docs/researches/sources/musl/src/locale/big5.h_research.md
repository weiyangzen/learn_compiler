# Research: sources/musl/src/locale/big5.h

## Purpose

Provides the Big5 conversion lookup table data used by locale/iconv-style multibyte character conversion code.

## Important APIs/Data Structures

The file has no large local type surface; its important API is the single exported libc symbol or table declared by the translation unit.

## Control Flow

`big5` follows a compact helper flow with validation, direct table/locale access, and fallback behavior for missing locale data.

## Dependencies

Direct includes: none in this file.

Subsystem dependency: locale state, message catalog mappings, and libc allocation/mapping helpers.

## Integration Points

Integrated with locale objects, message catalogs, and conversion tables. The public libintl/nl_types/locale APIs consume these helpers through hidden symbols and shared locale state.

## Risks

Locale data risk: malformed catalogs, missing mappings, plural-expression parsing, and global binding state can affect fallback behavior and errno preservation.

## Test/Build Signals

Build signal: compile locale sources with hidden locale structures and generated/table headers available. Runtime signal: locale/gettext/catalog tests should cover C locale fallback, valid translated lookups, malformed or missing catalog files, and errno preservation.
