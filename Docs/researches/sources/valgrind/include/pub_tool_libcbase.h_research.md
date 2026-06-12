# Research: sources/valgrind/include/pub_tool_libcbase.h

## Purpose

`pub_tool_libcbase.h` declares Valgrind's standalone libc-like base routines for tools. It provides character classification, numeric parsing, string and memory functions, tokenization, address parsing, alignment/address helpers, sorting, power-of-two checks, random generation, and Adler-32 checksums.

## Important APIs and Data Structures

Important APIs include `VG_(isspace)`, `VG_(isdigit)`, `VG_(tolower)`, `VG_(strtoll10)`, `VG_(strtoll16)`, `VG_(strtoull10)`, `VG_(strtoull16)`, `VG_(strtod)`, `VG_(strlen)`, `VG_(strlcpy)`, comparison/search/string-copy functions, `VG_(strtok_r)`, `VG_(parse_Addr)`, `VG_(parse_UInt)`, `VG_(parse_enum_set)`, `VG_(memcpy)`, `VG_(memmove)`, `VG_(memset)`, `VG_(memcmp)`, `VG_(bzero_inline)`, `VG_(ssort)`, `VG_(log2)`, `VG_(log2_64)`, `VG_(random)`, and `VG_(adler32)`. Macros include `VG_STREQ`, `VG_STREQN`, alignment tests, rounding helpers, page rounding, and `VG_MAKEDEV`.

## Control Flow

Most functions are ordinary libc-style utilities. Parsing functions advance end pointers or input pointers according to successful conversion. `VG_(bzero_inline)` has an inline fast path for aligned word-sized zeroing up to 12 words and falls back to `VG_(memset)`.

## Dependencies

It includes `pub_tool_basics.h`. Some macros require `VKI_PAGE_SIZE` from the kernel-interface headers even though this file does not include `pub_tool_vki.h` itself.

## Integration Points

Option parsing, gdb monitor parsing, file-name expansion, suppression parsing, hash/comparison helpers, allocator initialization, and many tool data structures use these routines instead of host libc to remain within Valgrind's controlled runtime.

## Risks

The numeric parsers intentionally do not check 64-bit overflow, so callers must validate ranges. `VG_(strtod)` supports only a limited decimal form and not exponents, hex floats, or NaN. Page macros require prior vki inclusion. String macros return `False` on NULL inputs rather than treating NULL as an empty string.

## Test and Build Signals

Signals include parser edge cases, option parsing tests, overlap behavior for `memmove`, alignment and rounding tests, `bzero_inline` size/alignment cases, checksum fixtures, and builds that catch missing `VKI_PAGE_SIZE` includes.
