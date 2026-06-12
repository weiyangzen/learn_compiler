# Research: sources/nasm/nasmlib/md5c.c

## Purpose
Implements the MD5 digest algorithm used by NASM, notably for CodeView source-file hashing.

## Important APIs/Data Structures
Exports `MD5Init`, `MD5Update`, `MD5Final`, and `MD5Transform`; uses `MD5_CTX` from `md5.h`. Internal macros `F1`-`F4` and `MD5STEP` implement round functions.

## Control Flow
Initialization seeds the four digest words. Update accumulates bit counts, buffers partial blocks, byte-swaps on big-endian hosts, and transforms full 64-byte blocks. Final pads the message, appends length, transforms, byte-reverses if needed, and clears context.

## Dependencies
Depends on `md5.h`, endian configuration (`WORDS_LITTLEENDIAN`), and fixed-width integer behavior.

## Integration Points
`output/codeview.c` uses it to emit MD5 checksums in CodeView source-file records. Other consumers can use it as a conventional streaming digest API.

## Risks
MD5 is not cryptographically safe for security decisions; here it is format metadata. Endianness handling must remain correct for non-little-endian builds.

## Test/Build Signals
Known MD5 test vectors should pass for empty string, short strings, and multi-block input. CodeView tests can verify emitted hashes match source files.
