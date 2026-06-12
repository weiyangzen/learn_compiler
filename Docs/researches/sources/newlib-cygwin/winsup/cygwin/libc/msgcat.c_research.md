# Research: sources/newlib-cygwin/winsup/cygwin/libc/msgcat.c

## Purpose

`msgcat.c` implements X/Open message catalog operations for Cygwin: opening catalogs, retrieving messages by set and id, caching catalog mappings, and closing catalogs.

## Important APIs/Data Structures

Public APIs are `catopen`, `catgets`, and `catclose`. Internal data structures include `struct catentry`, an `SLIST` cache, `_nls_cat_hdr`, `_nls_set_hdr`, `_nls_msg_hdr`, and `nl_catd` data mapped from catalog files. Important macros include `NLERR`, `NLRETERR`, `SAVEFAIL`, and the Cygwin `_DEFAULT_NLS_PATH`.

## Control Flow

`catopen` validates the name, determines language from LC_MESSAGES or `LANG`, checks the cache, expands `NLSPATH` templates such as `%L`, `%l`, `%t`, `%c`, and `%N`, and calls `load_msgcat` on the first existing path. `load_msgcat` opens, stats, mmaps, validates magic, allocates `nl_catd`, and caches success or failure. `catgets` binary-searches set and message headers and returns the default string on miss. `catclose` decrements cache references and frees mappings at zero.

## Dependencies

Dependencies include `winsup.h`, Cygwin locale access, `mmap`, `stat`, `open`, `fstat`, `ntohl`, `<nl_types.h>`, `<sys/queue.h>`, and catalog binary structures exposed through `_NLS_PRIVATE`.

## Integration Points

This file provides libc catalog support for localized messages. It integrates with Cygwin locale selection and filesystem catalog locations under `/usr/share/locale`.

## Risks

Risks include cached negative lookups, path-template overflow, stale mmapped catalog files, binary catalog endianness and magic validation, and disabled locking macros in the Cygwin branch. Invalid `nl_catd` values return defaults while setting `errno`.

## Test/Build Signals

Build signals include successful compilation with private NLS structures and locale internals. Tests should cover absolute paths, `NLSPATH` expansion, LC_MESSAGES lookup, missing catalogs, bad magic, repeated opens and closes, cache refcounts, and binary-search retrieval.
