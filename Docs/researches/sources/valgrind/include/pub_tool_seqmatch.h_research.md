# Research: sources/valgrind/include/pub_tool_seqmatch.h

## Purpose

`pub_tool_seqmatch.h` declares a generic wildcard sequence matcher and a string-specific mini-regexp matcher. It supports `*` and `?` matching for arbitrary pattern and input element types.

## Important APIs and Data Structures

`VG_(generic_match)` matches a pattern sequence against an input sequence using callback predicates for star, query, and literal equality. It can also lazily construct input elements through `inputCompleter` and `haveInputInpC`. `VG_(string_match)` applies the same concepts to `HChar` strings, where `*` matches any number of characters and `?` matches one.

## Control Flow

`generic_match` recursively processes pattern elements. Star elements are matched frugally, consuming the minimum input needed for the rest of the pattern to match. `matchAll` controls whether the whole input must be consumed or only a prefix must match.

## Dependencies

It includes `pub_tool_basics.h` for `UWord`, `SizeT`, `Bool`, and `HChar`. It has no global state and is documented as thread-safe and reentrant.

## Integration Points

The error manager uses this kind of matching for suppressions, including nested matching at frame and function/object-name levels. Tools can use it for monitor commands or pattern-based filters.

## Risks

Recursion depth equals the number of `*` pattern elements and has no guard, so pathological patterns can overflow the stack. There is no escape mechanism for literal `*` or `?` in `string_match`. Callback equality must handle lazy input completion correctly.

## Test and Build Signals

Signals include exact, prefix, star, query, empty pattern/input, ambiguous wildcard, lazy-input, and pathological recursion tests. Reentrancy can be tested by nested calls from equality callbacks or suppression-style matching.
