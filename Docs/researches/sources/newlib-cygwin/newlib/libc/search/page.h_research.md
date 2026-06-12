# Research: sources/newlib-cygwin/newlib/libc/search/page.h

## Purpose
Documents and defines the physical page format for Berkeley hash database pages.

## Important APIs/Data Structures
`PAIRSIZE`, `BIGOVERHEAD`, `KEYSIZE`, `OVFLSIZE`, `FREESPACE`, `OFFSET`, `PAIRFITS`, `PAGE_META`, and `SPLIT_RETURN`.

## Control Flow
Macros compute whether key/data pairs fit, where free space and offsets live in a page, and how split operations communicate old/new/next pages.

## Dependencies
`HASH` internals that provide `BUFHEAD`, `DBT`, and `__uint16_t` types before including this header.

## Integration Points
Used by `hash.c`, `hash_page.c`, and `hash_bigkey.c` to manipulate bucket and overflow pages.

## Risks
Macros assume the page offset table layout exactly matches the documented Berkeley format. Off-by-one or size changes corrupt on-disk databases.

## Test/Build Signals
Build signals are hash source compilation. Tests should insert/delete keys around page capacity, overflow thresholds, and split boundaries.
