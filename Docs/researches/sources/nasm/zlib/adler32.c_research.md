# Research: sources/nasm/zlib/adler32.c

## Purpose
This zlib source computes Adler-32 checksums and combines checksums for concatenated streams. In this NASM copy, the 64-bit combine export is disabled behind a `NASM hack` block.

## Important APIs/Data Structures
Public functions are `adler32_z`, `adler32`, and `adler32_combine`. Internal helper `adler32_combine_` implements the combination formula. Constants and macros include `BASE`, `NMAX`, unrolled `DO1` through `DO16`, and `MOD` variants with optional `NO_DIVIDE`.

## Control Flow
`adler32_z` splits the input checksum into `adler` and `sum2`, handles one-byte and null-buffer fast paths, processes short buffers directly, processes large buffers in `NMAX` chunks with unrolled 16-byte loops, then recombines the sums. `adler32` adapts `uInt` length to `z_size_t`. `adler32_combine_` validates length, reduces it modulo `BASE`, and combines the two checksums mathematically.

## Dependencies
It includes `zutil.h` for zlib types and macros such as `uLong`, `Bytef`, `z_size_t`, `z_off_t`, `z_off64_t`, `ZEXPORT`, `Z_NULL`, and `local`.

## Integration Points
NASM uses this as part of its embedded zlib support. The exported zlib-compatible APIs can be called by compression/decompression code that needs checksum calculation or checksum combination.

## Risks
Modulo arithmetic is carefully bounded; changing `NMAX` or unroll logic can overflow 32-bit accumulators. The `NO_DIVIDE` path assumes `BASE` is 65521. Negative `len2` intentionally returns `0xffffffffUL`, which callers may treat as an error clue rather than a valid checksum.

## Test/Build Signals
Good signals are zlib checksum test vectors, combine tests where `adler32_combine(adler(A), adler(B), len(B))` equals `adler(A+B)`, and successful compilation with and without `NO_DIVIDE`.
