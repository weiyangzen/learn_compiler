# Research: sources/nasm/include/md5.h

## Purpose
`md5.h` declares NASM's MD5 hashing context and functions.

## Important APIs/Data Structures
- `MD5_HASHBYTES` is 16.
- `MD5_CTX` stores four 32-bit buffer words, two 32-bit bit counters, and a 64-byte input block.
- Functions: `MD5Init`, `MD5Update`, `MD5Final`, `MD5Transform`, and `MD5End`.

## Control Flow
The header has no implementation. Normal use initializes a context, streams bytes through `MD5Update`, finalizes into a 16-byte digest, and optionally formats with `MD5End`.

## Dependencies
It includes `compiler.h` for fixed-width integer types.

## Integration Points
Any NASM subsystem needing stable content hashes can use this API without exposing the implementation. It is independent of disassembler code in this work item.

## Risks
MD5 is cryptographically broken and should not be used for security. The context layout is part of the C API, so implementation changes must preserve callers that allocate it directly.

## Test/Build Signals
Known-answer MD5 test vectors validate implementation linkage. Build tests verify the context and prototypes match the implementation.
