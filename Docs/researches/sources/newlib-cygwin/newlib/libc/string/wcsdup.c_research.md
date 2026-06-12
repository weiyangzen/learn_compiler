# Research: sources/newlib-cygwin/newlib/libc/string/wcsdup.c

## Purpose
Allocates and returns a duplicate wide string.

## Important APIs/Data Structures
Primary symbol(s): `_wcsdup_r`, `wcsdup`. Included interfaces: `reent.h`, `stdlib.h`, `wchar.h`. Compile-time switches seen here: `_REENT_ONLY`.

## Control Flow
The reentrant helper allocates `(wcslen + 1) * sizeof(wchar_t)` and copies with `wcscpy`; the public wrapper uses `_REENT`.

## Dependencies
Depends only on interfaces visible from its includes (`reent.h`, `stdlib.h`, `wchar.h`). Reentrancy storage is accessed through newlib `_reent` hooks. Wide-character types and standard wide-string contracts drive pointer arithmetic and terminator handling. Conditional behavior is selected by `_REENT_ONLY`.

## Integration Points
Integrated as the wide-character counterpart of the string API, sharing libc export and documentation patterns with the byte-string routines.

## Risks
Risks include off-by-one errors in wide-character counts, missing terminators, locale/case behavior for wide characters, and byte-count versus element-count confusion.

## Test/Build Signals
Exercise empty wide strings, bounded counts, terminator matching, non-ASCII wide characters, truncation paths, and locale-sensitive cases where present.

## Source Notes
This report is based only on `sources/newlib-cygwin/newlib/libc/string/wcsdup.c` from work item `group_006663`. The source has 56 line(s); extracted symbols: `_wcsdup_r`, `wcsdup`.
