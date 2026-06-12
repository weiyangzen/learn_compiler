# Research: sources/valgrind/none/tests/sha1_test.c

## Purpose
Embeds a compact SHA-1 implementation and hashes `abc`; historically this stressed Valgrind translation size and instruction handling rather than validating digest output in C.

## Important APIs/Data Structures
Defines `SHA1_CTX`, functions `SHA1Transform`, `SHA1Init`, `SHA1Update`, and `SHA1Final`, endian-dependent macros `blk0`/`blk`, rotate macro `rol`, and unrolled round macros `R0`..`R4`.

## Control Flow
`main()` initializes a SHA-1 context, updates it with three bytes `abc`, finalizes into a 20-byte digest buffer, and returns 0. The transform function performs the fully unrolled 80-step compression.

## Dependencies
Depends on `<config.h>`, `<string.h>`, `<sys/types.h>`, and optional endian headers selected by configure macros. Requires `BYTE_ORDER` to be defined.

## Integration Points
Acts as a CPU/intensive generic none regression with a known cryptographic workload and historical context in the file comments.

## Risks
Digest bytes are not printed or checked, so failures are primarily crashes/assertions/tool regressions rather than wrong-result detection. Endianness configuration is mandatory.

## Test/Build Signals
Passing run exits 0. Build failures usually involve missing endian macros or type definitions; runtime failures indicate translation or memory-state regressions.
