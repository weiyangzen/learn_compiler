# Research: sources/uclibc-ng/utils/poparser.h

## Purpose
Declares the PO parser interface and data types shared by gettext utility implementations.

## Important APIs/Data Structures
- `enum po_entry` identifies `pe_msgid`, `pe_plural`, `pe_ctxt`, `pe_msgstr`, continuation strings, invalid lines, and bounds.
- `struct po_info` carries callback type, decoded text pointer, charset, plural count, and text length.
- `typedef int (*poparser_callback)(struct po_info *info, void *user)` defines consumer callbacks.
- `struct po_parser` stores parser state, work buffer, callback, and callback data.

## Control Flow
No parser logic is implemented here; callers allocate storage, call `poparser_init`, feed lines with `poparser_feed_line`, then flush with `poparser_finish`.

## Dependencies
Includes `<unistd.h>` for `size_t` in this environment, though `<stddef.h>` would be the narrower dependency.

## Integration Points
Included by `poparser.c`, `msgfmt.c`, and `msgmerge.c`.

## Risks
`charset[12]` constrains recognized charset names. Callback text points into the parser work buffer and is only valid until the next parser mutation. The header does not document abort-on-invalid-input behavior.

## Test/Build Signals
Header self-sufficiency should be checked by compiling a consumer that includes only this header and defines a callback. ABI-sensitive tests should confirm enum values used by `msgfmt` arrays remain stable.
