# Research: sources/newlib-cygwin/newlib/libc/search/hash_page.c

## Purpose
Implements low-level Berkeley hash page manipulation, overflow allocation, page I/O, and bucket splitting.

## Important APIs/Data Structures
`__addel`, `__delpair`, `__split_page`, `__add_ovflpage`, `__get_page`, `__put_page`, `__ibitmap`, `__free_ovflpage`, `putpair`, `overflow_page`, `first_free`, and `SPLIT_RETURN`.

## Control Flow
The file initializes and edits page offset tables, adds and removes key/data pairs, allocates overflow pages and bitmaps, writes/reads pages to backing storage, splits buckets during table growth, and falls back to `ugly_split` when overflow chains make redistribution hard.

## Dependencies
`hash.h`, `page.h`, `extern.h`, file I/O, allocation, errno, optional signals/debug code, and buffer cache functions.

## Integration Points
This is the storage engine layer beneath `hash.c` and the big-key routines.

## Risks
The code directly mutates packed page metadata; small offset or endian mistakes corrupt persisted DB files. Temporary backing files for in-memory DBs and overflow bitmap accounting must be balanced carefully.

## Test/Build Signals
Tests should stress page-full insertion, deletion compaction, overflow bitmap allocation/free, split growth, disk sync, and recovery from malformed pages.
