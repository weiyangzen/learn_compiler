# Research: sources/uclibc-ng/libcrypt/des.c

## Purpose

`des.c` implements traditional DES-based Unix `crypt(3)` support and the legacy `setkey()` and `encrypt()` APIs for uClibc-ng libcrypt. It is derived from FreeSec/NetBSD code and provides the `__des_crypt()` helper used by the public `crypt()` dispatcher for non-modular salts.

## Important APIs and Data Structures

- `char *__des_crypt(const unsigned char *key, const unsigned char *setting)` returns the traditional DES crypt string in a static output buffer.
- `void setkey(const char *key)` converts a 64-bit bit-string key into packed bytes and initializes DES subkeys.
- `void encrypt(char *block, int flag)` encrypts or decrypts a 64-bit bit-string block using the current key.
- `static void des_setkey(const char *key)` builds encryption and decryption key schedules.
- `static int do_des(u_int32_t l_in, u_int32_t r_in, u_int32_t *l_out, u_int32_t *r_out, int count)` runs repeated DES rounds, with positive counts encrypting and negative counts decrypting.
- Global state includes `en_keysl/en_keysr`, `de_keysl/de_keysr`, `saltbits`, `old_salt`, and cached raw key words.
- Lookup data comes from `des_tables.c`, including permutation masks, compression masks, S-box tables, and final permutation masks.
- Encoding tables include `ascii64`, `key_shifts`, `bits32`, `and bits8`.

## Control Flow

`__des_crypt()` initializes DES state, copies up to eight key characters into an eight-byte DES key buffer while shifting each character left one bit, and calls `des_setkey()`. The active old-style path sets the iteration count to 25, derives a 12-bit salt from the first two setting characters with `ascii_to_bin()`, writes the two-character salt prefix to the static output buffer, and calls `setup_salt()`.

The actual hash computation calls `do_des(0, 0, &r0, &r1, 25)`. `do_des()` applies the initial permutation, runs 16 DES rounds for each requested iteration using the current key schedule and salt-bit swapping, applies the final permutation, and returns the two 32-bit result halves. `__des_crypt()` then encodes the 64-bit result into the traditional 13-character crypt string using the `ascii64` alphabet and returns the static buffer.

`setkey()` packs a 64-character bit array into eight bytes and calls `des_setkey()`. `encrypt()` packs a 64-character bit block into two 32-bit words, sets a zero salt, invokes `do_des()` with count `1` or `-1` depending on the decrypt flag, and writes bit values back to the caller's block.

## Dependencies

The file depends on system type and endian helpers from `<sys/types.h>`, `<sys/param.h>`, `and <netinet/in.h>`, `public declarations from <crypt.h>`, `memory helpers from <string.h>`, `and internal declarations from libcrypt.h. It directly includes des_tables.c`, `so the generated/static DES lookup tables are part of this compilation unit. The implementation assumes 8-byte character arrays can be addressed as u_int32_t` arrays, as stated in the file header.

## Integration Points

`crypt.c` calls `__des_crypt()` for salts that do not start with `$`. The public legacy APIs `setkey()` and `encrypt()` are provided directly by this file in full crypt builds. `Makefile.in` selects this source with `crypt.c` and `md5.c` when `UCLIBC_HAS_CRYPT_IMPL` is enabled. The code also shares the libcrypt ABI with optional MD5/SHA crypt implementations through `libcrypt.h`.

## Risks

The implementation is not reentrant: key schedules, salt cache, old-key cache, and the `__des_crypt()` output buffer are static globals. Concurrent calls can race and return overwritten output. The file relies on unaligned `u_int32_t` loads from byte arrays, which the header calls out as an architecture assumption and which can fail or degrade on strict-alignment targets. Traditional DES crypt is cryptographically obsolete, but remains necessary for compatibility. Input validation is minimal; short or unusual salts are coerced through `ascii_to_bin()` and fallback salt-character behavior. The disabled extended-format branch under `#if 0` is dead code and can confuse maintenance if re-enabled without testing.

## Test and Build Signals

Build signals include successful compilation of `des.c` with `des_tables.c` available and with target architectures that tolerate or correctly handle the stated alignment assumptions. Runtime tests should compare known DES crypt vectors, one-character and two-character salts, repeated calls with the same key and salt to exercise caches, calls with different salts to exercise `setup_salt()`, and `setkey()`/`encrypt()` round trips for encrypt and decrypt modes. Threaded tests should document non-reentrancy or use external locking if the ABI is expected to be called concurrently.
