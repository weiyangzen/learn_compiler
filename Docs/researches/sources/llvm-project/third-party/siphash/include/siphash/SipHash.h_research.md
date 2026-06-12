# Research: sources/llvm-project/third-party/siphash/include/siphash/SipHash.h

## Purpose
This header provides a dependency-light, header-only SipHash implementation for LLVM and compiler-rt consumers.

## Important APIs/data structures
The only function template is in an anonymous namespace: `template <int cROUNDS, int dROUNDS, size_t outlen> void siphash(const unsigned char* in, uint64_t inlen, const unsigned char (&k)[16], unsigned char (&out)[outlen])`. It supports 8-byte and 16-byte outputs via `static_assert`. Macros implement little-endian loads/stores and the SipHash round: `ROTL`, `U32TO8_LE`, `U64TO8_LE`, `U8TO64_LE`, and `SIPROUND`.

## Control flow
The function initializes SipHash state constants, loads the two 64-bit key halves, applies output-length domain separation, processes full 8-byte input blocks with `cROUNDS`, packs remaining tail bytes through a fallthrough switch, performs final compression and `dROUNDS`, writes the first 64-bit result, and optionally performs the second 64-bit output pass for 16-byte results.

## Dependencies
It depends only on `<stddef.h>` and `<stdint.h>`. The use of `[[fallthrough]]` requires a C++ mode that accepts the attribute.

## Integration points
Because the function is in an anonymous namespace, each translation unit gets its own internal copy. Consumers instantiate it with the desired SipHash parameters, key, input bytes, and output array size.

## Risks
The macros are globally named and lack include guards in this file, so repeated inclusion or macro collisions are possible unless managed by the including context. Pointer arithmetic computes `ni + inlen - (inlen % 8)`, so callers must provide a valid buffer for the stated length. The implementation assumes little-endian byte packing by explicit shifts, not host-endian casts.

## Test/build signals
Primary signals are known-answer SipHash vectors for 8- and 16-byte outputs, compilation in LLVM-supported language modes, and no macro redefinition conflicts in translation units that include this header.
