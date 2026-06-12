# Research: sources/ninja/src/third_party/rapidhash/rapidhash.h

## Purpose
This third-party header implements `rapidhash`, a fast 64-bit non-cryptographic hash function based on wyhash-style multiply/xor mixing. It is platform-independent C/C++ inline code.

## Important APIs/data structures
Public entry points are `rapidhash(const void* key, size_t len)` and `rapidhash_withSeed(const void* key, size_t len, uint64_t seed)`. Internal helpers include `rapidhash_internal`, `rapid_mum`, `rapid_mix`, `rapid_read64`, `rapid_read32`, and `rapid_readSmall`. Constants include `RAPID_SEED` and `rapid_secret[3]`. Macros configure inlining, exception annotations, protected vs fast multiplication, loop unrolling, branch prediction, and endianness.

## Control flow
The default API calls the seeded API with `RAPID_SEED`, which calls `rapidhash_internal` with the default secret. The internal function mixes the seed with length and secret values, then chooses a short-input path for lengths up to 16 bytes or a long-input path that processes 48 or 96 byte blocks depending on unrolling. Tail bytes are read from the end of the remaining buffer, mixed with the secret, and finalized through `rapid_mum` and `rapid_mix`.

## Dependencies
The file uses `stdint.h`, `string.h`, optional MSVC intrinsics, compiler support for `__uint128_t` when available, and byte-swap intrinsics for big-endian targets. It has no Ninja-specific dependencies.

## Integration points
This header can back hash functions for maps, build-log keys, or any performance-sensitive content hashing in Ninja. It is header-only and can be included from C or C++ translation units.

## Risks
This is not a cryptographic hash and must not be used for adversarial security boundaries. The code intentionally reads multi-byte values with `memcpy`; this is portable for alignment but still depends on correct length-specific pointer arithmetic. Endianness detection falls back to little-endian with a warning if unknown. Defining conflicting protection or unroll macros causes compile errors.

## Test/build signals
No listed local test directly validates hash outputs. Build signals include successful compilation under supported compilers and stable known-answer tests if added for empty, short, medium, and long inputs with default and custom seeds.
