# Research: sources/newlib-cygwin/newlib/libc/stdlib/chacha_private.h

## Purpose
`chacha_private.h` embeds the ChaCha core used by the arc4random generator.

## Important APIs/Data Structures
It defines `u8`, `u32`, `chacha_ctx`, little-endian load/store macros, `QUARTERROUND`, constants `sigma` and `tau`, and static functions `chacha_keysetup`, `chacha_ivsetup`, and `chacha_encrypt_bytes`.

## Control Flow
`chacha_keysetup` loads a 128- or 256-bit key and constants into the 16-word state. `chacha_ivsetup` initializes the counter and IV words. `chacha_encrypt_bytes` copies state, runs 20 rounds in column/diagonal pairs, adds the original state, optionally XORs plaintext unless `KEYSTREAM_ONLY` is defined, serializes output, increments the block counter, and handles partial final blocks through a temporary buffer.

## Dependencies
It depends on `stdint.h`, the including file's definition of `KEYSTREAM_ONLY` when pure keystream output is desired, and integer types such as `u_int` from the surrounding environment.

## Integration Points
`arc4random.c` defines `KEYSTREAM_ONLY` before including this header so ChaCha generates random keystream bytes rather than encrypting caller plaintext.

## Risks
This is cryptographic primitive code: endian conversions, counter increments, round count, and zero/partial-block handling must not change accidentally. Static function definitions mean every including translation unit gets private copies.

## Test/Build Signals
Tests should include known-answer ChaCha vectors in non-`KEYSTREAM_ONLY` contexts and arc4random buffer-generation sanity in the including context.
