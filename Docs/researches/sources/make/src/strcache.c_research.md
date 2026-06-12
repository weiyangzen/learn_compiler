# Research: sources/make/src/strcache.c

## Purpose

`strcache.c` implements GNU Make's permanent string interning cache. It stores one canonical copy of repeated strings, returns stable pointers, and never frees cached strings during normal execution.

## Important APIs/Data Structures

- `struct strcache` is a fixed-size buffer node with offsets, remaining bytes, string count, and inline storage.
- `struct hugestring` stores strings too large for the normal cache/hash path.
- `strcache` is the active cache-list head; `fullcache` stores buffers considered too full for efficient insertion.
- `strings` is the hash table used to find existing interned strings.
- Public APIs are `strcache_init()`, `strcache_add()`, `strcache_add_len()`, `strcache_iscached()`, and `strcache_print_stats()`.
- Internal helpers include `new_cache()`, `copy_string()`, `add_string()`, `add_hugestring()`, `str_hash_1()`, `str_hash_2()`, `str_hash_cmp()`, and `add_hash()`.

## Control Flow

Callers first initialize the hash with `strcache_init()`. `strcache_add()` interns a nul-terminated string, while `strcache_add_len()` interns a length-limited string and creates a temporary nul-terminated key when needed. Both call `add_hash()`, which returns an existing hash entry when found or stores a new copy.

Small strings are copied into a `struct strcache` buffer selected by available space. If no buffer fits, a new buffer is allocated. Buffers with less free space than the observed average string size are moved to `fullcache`. Strings longer than `USHRT_MAX - 1` bypass normal interning and are copied into `hugestrings` without duplicate lookup.

`strcache_iscached()` checks whether a pointer falls inside any normal/full cache buffer or exactly matches a huge string. `strcache_print_stats()` reports storage and hash performance metrics.

## Dependencies

This file includes `makeint.h`, `<stddef.h>`, `<assert.h>`, and `hash.h`. It depends on make allocation helpers, hash functions/macros for interned strings, `USHRT_MAX`, and localized output for stats.

## Integration Points

- Parser and rule code store canonical filenames, targets, and pattern strings through the strcache.
- File database and dependency structures can compare or retain string pointers without owning/freeing them.
- `find_percent_cached()` in `read.c` may replace a cached escaped pattern with a newly cached unescaped version.
- Diagnostic/stat output can include cache performance when requested by the wider program.

## Risks

- Cached strings are intentionally permanent, so memory grows for the process lifetime.
- Huge strings are not deduplicated, trading simplicity for possible memory duplication.
- `strcache_add_len()` reads `str[len]` to test for an existing terminator, so callers must pass a buffer where that byte is addressable.
- Stats calculations assume at least one buffer/string in some paths; callers should initialize and populate before detailed stats.
- The buffer size must fit in `unsigned short`; changing constants requires preserving that invariant.

## Test/Build Signals

- Unit tests should verify duplicate interning returns the same pointer, length-limited additions preserve embedded prefixes, huge strings are accepted, and `strcache_iscached()` recognizes cached pointers.
- Stress tests should exercise many small strings, buffer rollover, and stats output.
- Integration signals include stable pointer lifetimes across parsing, rule creation, and rebuild processing.
