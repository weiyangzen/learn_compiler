# Research: sources/musl/src/locale/dcngettext.c

## Purpose

Implements gettext domain binding and plural-aware message lookup for a specific domain, category, locale map, and message count.

## Important APIs/Data Structures

Functions and aliases: `gettextdir`, `bindtextdomain`, `dummy_gettextdomain`, `dcngettext`, `dcgettext`, `dngettext`, `dgettext`, `weak_alias(dummy_gettextdomain -> __gettextdomain)`.

Data structures: `struct binding`, `struct msgcat`, `struct __locale_map`, `struct __locale_struct`.

Macros/constants: `malloc`, `calloc`, `realloc`, `free`.

## Control Flow

The lookup path validates inputs, locates an active binding and locale map, lazily maps the matching `.mo` file, parses plural rules, looks up the message key, evaluates the plural expression, and falls back to the original message on misses/errors while preserving `errno`.

## Dependencies

Direct includes: `<libintl.h>`, `<stdlib.h>`, `<string.h>`, `<errno.h>`, `<limits.h>`, `<sys/stat.h>`, `<sys/mman.h>`, `<ctype.h>`, `"locale_impl.h"`, `"atomic.h"`, `"pleval.h"`, `"lock.h"`, `"fork_impl.h"`.

Subsystem dependency: locale state, message catalog mappings, and libc allocation/mapping helpers.

## Integration Points

Integrated with locale objects, message catalogs, and conversion tables. The public libintl/nl_types/locale APIs consume these helpers through hidden symbols and shared locale state.

## Risks

Locale data risk: malformed catalogs, missing mappings, plural-expression parsing, and global binding state can affect fallback behavior and errno preservation. Allocation failures must leave public APIs in their documented fallback/error state. Mapped-file lifetime and validation need care to avoid stale pointers or accepting malformed on-disk data.

## Test/Build Signals

Build signal: compile locale sources with hidden locale structures and generated/table headers available. Runtime signal: locale/gettext/catalog tests should cover C locale fallback, valid translated lookups, malformed or missing catalog files, and errno preservation.
