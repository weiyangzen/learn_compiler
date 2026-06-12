# Research: sources/musl/src/locale/catopen.c

## Purpose

Implements locale/message-catalog helper `catopen` for musl's gettext, nl_catd, locale object, or character mapping support.

## Important APIs/Data Structures

Functions and aliases: `do_catopen`, `catopen`.

Macros/constants: `_BSD_SOURCE`, `V(p)`.

## Control Flow

The opener resolves the catalog path from `NLSPATH` or locale defaults, opens/maps the file, validates catalog headers and set/message indexes, and returns an opaque catalog handle.

## Dependencies

Direct includes: `<nl_types.h>`, `<string.h>`, `<stdint.h>`, `<endian.h>`, `<errno.h>`, `<langinfo.h>`, `<locale.h>`, `<sys/mman.h>`, `"libc.h"`.

Subsystem dependency: locale state, message catalog mappings, and libc allocation/mapping helpers.

## Integration Points

Integrated with locale objects, message catalogs, and conversion tables. The public libintl/nl_types/locale APIs consume these helpers through hidden symbols and shared locale state.

## Risks

Locale data risk: malformed catalogs, missing mappings, plural-expression parsing, and global binding state can affect fallback behavior and errno preservation. Mapped-file lifetime and validation need care to avoid stale pointers or accepting malformed on-disk data.

## Test/Build Signals

Build signal: compile locale sources with hidden locale structures and generated/table headers available. Runtime signal: locale/gettext/catalog tests should cover C locale fallback, valid translated lookups, malformed or missing catalog files, and errno preservation.
