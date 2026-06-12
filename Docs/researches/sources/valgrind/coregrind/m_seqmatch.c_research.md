# Research: sources/valgrind/coregrind/m_seqmatch.c

## Purpose
This module provides a small wildcard sequence matcher used by Valgrind core code. It supports `*` for any sequence and `?` for any single item, with a generic sequence interface plus a string-specific wrapper.

## Important APIs and Data Structures
`VG_(generic_match)` is the generic matcher. It accepts pattern and input buffers, element sizes, counts, current indexes, callbacks for detecting star and question wildcard pattern elements, a pattern/input equality callback, and optional input-completer callbacks for lazily available input.

`VG_(string_match)` specializes the generic matcher for `HChar` strings using local callbacks `charIsStar`, `charIsQuery`, and `char_p_EQ_i`. It calls `VG_(strlen)` for pattern and input lengths and runs in match-all mode.

## Control Flow
`VG_(generic_match)` follows the formal matching rules in the leading comment. For `*`, it uses non-greedy matching: first recursively tries the rest of the pattern against the current input position, and only if that fails advances the input and tail-recurses to try again. If input is exhausted, `*` is allowed to consume nothing and matching continues with the next pattern item.

For `?`, the matcher consumes one input item if available, otherwise fails. For literal pattern elements, it calls `pattEQinp` and advances both indexes on success. If the pattern ends before input, the result depends on `matchAll`: match-all fails, match-prefix succeeds. If both end together, matching succeeds.

## Dependencies
The file depends on core basics, assertions, `VG_(strlen)`, and the public sequence-match header. It does not allocate memory or use platform-specific services.

## Integration Points
Callers can use `VG_(string_match)` for simple wildcard string matching or `VG_(generic_match)` for arbitrary element arrays and lazily completed input. The public contract is declared in `pub_core_seqmatch.h`, with comments there referenced by this implementation.

## Risks
The star handling makes real recursive calls for one branch, so patterns with many stars and ambiguous matches can produce exponential behavior or deep recursion. There are arbitrary assertions limiting pattern/input counts below one million when input is not completer-backed. Callback correctness is essential: a bad `haveInputInpC` or equality function can make the matcher read invalid data or return inconsistent results.

## Test and Build Signals
The file contains commented match-all test cases covering empty strings, stars, multiple stars, question marks, exact-match failure, and combined wildcards. Useful tests should also cover match-prefix mode through `VG_(generic_match)`, lazy input completers, long patterns, and worst-case star backtracking behavior.
