# Research: sources/musl/src/locale/freelocale.c

## Purpose

Implements locale/message-catalog helper `freelocale` for musl's gettext, nl_catd, locale object, or character mapping support.

## Important APIs/Data Structures

Functions and aliases: `freelocale`, `weak_alias(freelocale -> __freelocale)`.

Macros/constants: `malloc`, `calloc`, `realloc`, `free`.

## Control Flow

`freelocale` follows a compact helper flow with validation, direct table/locale access, and fallback behavior for missing locale data.

## Dependencies

Direct includes: `<stdlib.h>`, `"locale_impl.h"`.

Subsystem dependency: locale state, message catalog mappings, and libc allocation/mapping helpers.

## Integration Points

Integrated with locale objects, message catalogs, and conversion tables. The public libintl/nl_types/locale APIs consume these helpers through hidden symbols and shared locale state.

## Risks

Locale data risk: malformed catalogs, missing mappings, plural-expression parsing, and global binding state can affect fallback behavior and errno preservation. Allocation failures must leave public APIs in their documented fallback/error state.

## Test/Build Signals

Build signal: compile locale sources with hidden locale structures and generated/table headers available. Runtime signal: locale/gettext/catalog tests should cover C locale fallback, valid translated lookups, malformed or missing catalog files, and errno preservation.
