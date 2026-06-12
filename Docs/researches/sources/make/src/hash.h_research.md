# Research: sources/make/src/hash.h

## Purpose
`hash.h` declares GNU Make's generic hash table interface and reusable hashing/comparison macros. It abstracts open-addressing storage over caller-supplied item pointers, hash functions, and comparison functions.

## Important APIs and Data Structures
`struct hash_table` stores the vector, primary and secondary hash callbacks, comparison callback, size/capacity/fill counters, collision/lookup/rehash statistics, and an `ht_in_map` guard bit.

Callback typedefs include `hash_func_t`, `hash_cmp_func_t`, `hash_map_func_t`, `hash_map_arg_func_t`, and `qsort_cmp_t`. Public operations include initialization, bulk loading, slot and item lookup, insertion, deletion, map traversal, freeing, statistics, and dumping.

The header exports `jhash()` and `jhash_string()` plus `hash_deleted_item` and `HASH_VACANT()`. It defines hash/compare macros for case-sensitive strings, fixed-length strings, case-insensitive strings when `HAVE_CASE_INSENSITIVE_FS` is enabled, integers, and addresses.

## Control Flow
There is no runtime control flow in the header. Compile-time flow chooses prototype style via `__P`, selects case-insensitive string behavior based on `HAVE_CASE_INSENSITIVE_FS`, and maps address/integer helpers to common macro implementations.

## Dependencies
The header includes `stdio.h` and `ctype.h`; macro users also require common libc functions such as `strcmp`, `memcmp`, and possibly `strcasecmp` to be declared by surrounding includes/configuration. The implementations are in `hash.c`.

## Integration Points
Subystems instantiate `struct hash_table` with suitable callbacks and can use the provided macros to implement those callbacks with consistent hashing semantics. The string macros are optimized for Make's string cache by short-circuiting pointer-identical strings before calling `strcmp` or `memcmp`.

## Risks
Many helpers are macros that evaluate arguments in local contexts and require a `RESULT` lvalue. Integer comparison subtracts values into an `int`, which can overflow or truncate if used with wide integer keys. Case-insensitive behavior changes with filesystem configuration, so tables keyed by paths must use matching callbacks consistently. `HASH_VACANT()` treats both NULL and the deletion sentinel as vacant; real items must never equal the sentinel.

## Test and Build Signals
Build coverage should include ANSI, C++, and legacy prototype configurations where relevant. Runtime tests should instantiate tables with string, fixed-length string, integer, and address callbacks, with separate coverage for case-insensitive filesystem builds.
