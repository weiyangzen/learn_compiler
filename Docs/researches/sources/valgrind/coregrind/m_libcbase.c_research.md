# Research: sources/valgrind/coregrind/m_libcbase.c

## Purpose

`m_libcbase.c` implements standalone libc-like helpers for Valgrind core. It provides character classification, numeric parsing, string and memory routines, enum-set parsing, sorting, simple randomness, logarithm helpers, and Adler-32 checksums without depending on the host libc.

## Important APIs/data structures

- Character and conversion helpers include `VG_(isspace)`, `VG_(isdigit)`, `VG_(tolower)`, `VG_(strtoll10)`, `VG_(strtoull10)`, `VG_(strtoll16)`, `VG_(strtoull16)`, and `VG_(strtod)`.
- String helpers include `VG_(strlen)`, `VG_(strnlen)`, `VG_(strcat)`, `VG_(strncat)`, `VG_(strpbrk)`, `VG_(strcpy)`, `VG_(strncpy)`, `VG_(strlcpy)`, comparisons, substring search, `VG_(strchr)`, `VG_(strrchr)`, `VG_(strtok)`, `VG_(strtok_r)`, `VG_(strspn)`, and `VG_(strcspn)`.
- Parsers include `VG_(parse_Addr)`, `VG_(parse_UInt)`, and `VG_(parse_enum_set)`.
- Memory helpers include `VG_(memcpy)`, `VG_(memmove)`, `VG_(memset)`, and `VG_(memcmp)`.
- Sorting is implemented by Bentley-McIlroy quicksort through private `bm_*` helpers and public `VG_(ssort)`.
- Miscellaneous helpers include `VG_(log2)`, `VG_(log2_64)`, `VG_(random)`, and `VG_(adler32)`.

## Control flow

Numeric conversion functions skip whitespace, accept limited signs or prefixes, accumulate digits, and update `endptr` to the first unconverted character. String functions are straightforward loops over NUL-terminated buffers, with `VG_(strtok)` using a static save pointer and `VG_(strtok_r)` carrying caller state. `VG_(parse_enum_set)` tokenizes comma-separated input, matches it against comma-separated allowed tokens, supports optional `all` and `none`, and returns a bitset.

Memory functions optimize common alignment cases where possible but fall back to byte loops. `VG_(ssort)` delegates to a local quicksort that uses insertion sort for tiny arrays, median-of-three or pseudomedian pivot selection for larger arrays, duplicate partitioning, vector swaps, and tail-recursion elimination to bound stack usage. `VG_(adler32)` follows zlib's block algorithm with deferred modulo reductions.

## Dependencies

The file includes only core basics, debug logging, assertion exit support, and its own public header. It intentionally avoids normal libc and heap allocation. The disabled local assert block documents why ordinary `vg_assert` is not used here: it would create cyclic dependencies.

## Integration points

These helpers are foundational for early and low-level core code that cannot call host libc directly. Public declarations are in `pub_core_libcbase.h`, and other modules rely on this file for deterministic string/memory behavior, option parsing, enum parsing, checksums, sorting, and simple pseudo-random values.

## Risks

The functions are intentionally small libc substitutes, not complete standards-conforming replacements. Numeric conversions do not detect overflow. `VG_(strtod)` handles only simple decimal forms, not exponents or special values. `VG_(strlcpy)` uses `m < n - 1`, so callers must be careful with `n == 0` despite the later NUL guard. `VG_(strrchr)` starts from `strlen(s)` and uses `while (--n > 0)`, so it does not report a match at index zero. `VG_(strtok)` is stateful and non-reentrant. `VG_(memcpy)` is not safe for overlapping ranges; callers need `VG_(memmove)`.

## Test/build signals

Build signals are broad because nearly every core module can depend on these symbols. Focused tests should cover conversion end pointers, decimal and hex signs/prefixes, enum-set combinations including invalid mixes of `all`, `none`, and specific values, aligned and unaligned memory operations, overlapping `memmove`, sort correctness with duplicates and varied element sizes, deterministic `VG_(random)` seeding, known Adler-32 vectors, and edge cases such as empty strings, zero lengths, and NULL haystacks for substring search.
