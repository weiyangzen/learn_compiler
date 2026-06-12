# Research: sources/newlib-cygwin/winsup/testsuite/libltp/lib/pattern.c

## Purpose
This helper fills buffers with repeated byte patterns and verifies buffers against those patterns, including a shifted starting offset. It is meant for filesystem and I/O tests that need deterministic data contents.

## Important APIs and Data Structures
- `pattern_fill(char *buf, int buflen, char *pat, int patlen, int patshift)` writes a repeated pattern into `buf`.
- `pattern_check(char *buf, int buflen, char *pat, int patlen, int patshift)` returns `0` for a match and `-1` for a mismatch.
- No custom structures are defined.

## Control Flow
Both functions reduce `patshift` modulo `patlen` when `patlen` is nonzero. They handle the first pattern cycle in up to two pieces: from `pat + patshift` to the end of the pattern, then from the pattern start through the shifted prefix. After one full shifted cycle is present, `pattern_fill` doubles by copying from the beginning of `buf`, while `pattern_check` compares later chunks against the already-checked prefix.

## Dependencies
- `<string.h>` for `memcpy` and `memcmp`.
- Local `pattern.h` for declarations.

## Integration Points
The module is reusable by low-level I/O tests that write known patterns and later validate file or device contents. The shift argument lets a caller validate data starting at nonzero offsets without constructing a new pattern buffer.

## Risks
- `patlen == 0` leads to `nb = patlen - patshift`, and if `patshift` is also zero the code can enter comparisons/copies of length zero and then a loop with no progress. Callers must provide a positive pattern length.
- Integer parameters are signed; negative lengths or shifts are not guarded.
- The implementation assumes non-overlapping source pattern and destination except for the deliberate self-copy from `buf`.

## Test/Build Signals
- No local unit-test block is present.
- Compile success only requires the local header and standard C library; runtime validation is indirect through consumers.
