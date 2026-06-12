# Research: sources/newlib-cygwin/winsup/cygwin/ctype.cc

## Purpose

`ctype.cc` updates Cygwin/newlib character classification tables when locale charset changes. It selects charset-specific ctype data for ISO-8859 and code-page locales while preserving compatibility with global `__ctype_ptr__`.

## Important APIs/Data Structures

- `__set_ctype(struct __locale_t *loc, const char *charset)` is called from newlib `setlocale`.
- External tables: `_ctype_b`, `__ctype_cp`, and `__ctype_iso`.
- Charset index helpers: `__iso_8859_index` and `__cp_index`.
- Global compatibility pointer: `__ctype_ptr__`.

## Control Flow

`__set_ctype` inspects the first character of `charset`. For ISO names, it maps the suffix after `ISO-8859-`, defaults unknown ISO values to the leading ISO-8859-1 element, and offsets the index because the table has a leading default entry. For code-page names beginning with `C`, it maps the numeric suffix after `CP`.

If no charset-specific table is found, it falls back to `_ctype_b`. It stores `ctype_ptr + 127` in the locale object, matching newlib's expected signed-char indexing convention. If the locale is the global locale, it also updates `__ctype_ptr__`.

## Dependencies

- newlib locale internals from `../locale/setlocale.h`.
- newlib ctype data arrays and charset index helpers.
- Standard ctype/wctype/stdlib headers.

## Integration Points

- Called by newlib locale changes, so libc classification macros/functions see the correct table.
- Maintains legacy applications that read `__ctype_ptr__` directly.
- Shares charset naming assumptions with newlib's ISO and CP index helpers.

## Risks

- The dispatch depends on charset string prefixes and fixed offsets (`charset + 9`, `charset + 2`).
- Only ISO-8859 and CP table families are handled specially; other charsets use the default table.
- Global pointer update only happens for the global locale, so per-locale consumers must use `loc->ctype_ptr`.

## Test/Build Signals

- Locale tests should set ISO-8859 and CP locales and verify classification changes.
- Unknown charset tests should confirm fallback to `_ctype_b`.
- Compatibility tests should confirm `__ctype_ptr__` changes when the global locale changes.
