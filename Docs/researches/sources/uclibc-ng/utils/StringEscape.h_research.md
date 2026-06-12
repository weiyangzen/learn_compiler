# Research: sources/uclibc-ng/utils/StringEscape.h

## Purpose
Declares the PO utility string escape/unescape helper API.

## Important APIs/Data Structures
- Include guard `STRINGESCAPE_H`.
- Function declarations: `escape()` and `unescape()`.
- Comment `RcB: DEP "StringEscape.c"` documents the implementation dependency for local tooling.

## Control Flow
No runtime control flow; this is a declaration header.

## Dependencies
Includes `<stddef.h>` for `size_t`.

## Integration Points
Included by `poparser.c` and `msgmerge.c`; paired with `StringEscape.c` in `DEPS-msgfmt`/`DEPS-msgmerge` build rules.

## Risks
The functions take mutable `char *` input even though they do not need to modify normal input, limiting const-correct callers. The header does not document truncation or abort behavior from the implementation.

## Test/Build Signals
Compile users with this header and `StringEscape.c` linked. Header self-sufficiency can be tested by including it first in an empty C file.
