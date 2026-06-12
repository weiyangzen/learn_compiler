# Research: sources/newlib-cygwin/winsup/cygwin/local_includes/collate.h

## Purpose

`collate.h` declares internal collation helpers used by Cygwin libc components such as glob and regular-expression compilation.

## Important APIs/Data Structures

- Extern data: `__collate_load_error`.
- Wide-character range comparison APIs: `__wcollate_range_cmp()` and `__wscollate_range_cmp()`.
- Unicode helper APIs: `is_unicode_equiv()`, `is_unicode_coll_elem()`, and `next_unicode_char()`.

## Control Flow

The header has no implementation flow. It exposes C-linkage prototypes so C and C++ libc files can query collation order, equivalence classes, collating elements, and multi-codepoint Unicode sequences.

## Dependencies

The declarations require wide-character types such as `wint_t` and `size_t` from including contexts. The `extern "C"` guard supports inclusion from C++ sources.

## Integration Points

Pattern matching and locale-sensitive range handling use these functions to interpret bracket expressions and collation ranges consistently with Cygwin locale data.

## Risks

Callers depend on consistent locale state and correct recognition of Unicode equivalence/collating elements. Since the header does not include the type headers itself, include order must provide required wide-character definitions.

## Test/Build Signals

Build signals include successful compilation of glob, regex, and locale code including this header. Runtime tests should cover locale-sensitive ranges, Unicode equivalence classes, multi-character collating elements, and behavior when collation data fails to load.
