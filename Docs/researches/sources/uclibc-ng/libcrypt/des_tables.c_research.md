# Research: sources/uclibc-ng/libcrypt/des_tables.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_a93e9c5ee886_0001: lines 1-4481
- chunk_a92553287bb6_0002: lines 4482-4758

## Synthesized Findings

### chunk_a93e9c5ee886_0001 lines 1-4481

# Chunk Research: chunk_a93e9c5ee886_0001

Source path: `sources/uclibc-ng/libcrypt/des_tables.c`
Line range: 1-4481

## Scope

This chunk is the beginning and most of the generated DES lookup-table file included directly by `sources/uclibc-ng/libcrypt/des.c`. It contains a disabled table-generation program under `#if 0` and the active precomputed `static const` tables used by the DES key schedule and block transform.

The requested range covers:

- Disabled generator logic and dump helpers: lines 1-303.
- Active initial-permutation masks: `ip_maskl` lines 305-827 and `ip_maskr` lines 828-1350.
- Active final-permutation masks: `fp_maskl` lines 1351-1873 and `fp_maskr` lines 1874-2396.
- Active key initial-permutation masks: `key_perm_maskl` lines 2397-2663 and `key_perm_maskr` lines 2664-2930.
- Active key compression-permutation masks: `comp_maskl` lines 2931-3197 and `comp_maskr` lines 3198-3464.
- The active merged S-box table `m_sbox` beginning at line 3465, but only through line 4481. The `m_sbox` initializer continues past this chunk and closes at line 4495.

The active `psbox` table starts at line 4496 and is outside this chunk, although the disabled generator and runtime DES round both show how `psbox` relates to `m_sbox`.

## APIs And Data Defined

This file does not expose normal external APIs. Because `des.c` includes `des_tables.c` textually, each active table has internal linkage inside the resulting translation unit:

- `static const u_int32_t ip_maskl[8][256]` and `ip_maskr[8][256]`: byte-indexed OR masks for DES initial permutation, producing the left and right 32-bit halves.
- `static const u_int32_t fp_maskl[8][256]` and `fp_maskr[8][256]`: byte-indexed OR masks for the final permutation, again split into output left and right halves.
- `static const u_int32_t key_perm_maskl[8][128]` and `key_perm_maskr[8][128]`: 7-bit-per-byte lookup masks that apply the DES PC-1 key permutation and split the 56 effective key bits into two 28-bit halves.
- `static const u_int32_t comp_maskl[8][128]` and `comp_maskr[8][128]`: 7-bit lookup masks for the PC-2 compression permutation that converts rotated 28-bit key halves into split 24-bit portions of a 48-bit round subkey.
- `static const u_char m_sbox[4][4096]`: merged S-box table. Each 12-bit index combines two 6-bit DES S-box inputs into one byte whose high and low nibbles are the two 4-bit S-box outputs. Only the first 4,080 bytes of this table are in the requested range; the last 16 initializer lines are in the next chunk.

The disabled `#if 0` block also defines the source DES permutation arrays and generator routines:

- DES constants: `IP[64]`, `key_perm[56]`, `comp_perm[48]`, `sbox[8][64]`, and `pbox[32]`.
- A generator-only `des_init(void)` that constructs all active tables from those constants.
- `dump_u_int32_t`, `dump_u_char`, dump macros, and `dump_des(void)`, which print C initializers for the precomputed tables.

## Control Flow

There is no active runtime control flow in this chunk; all compiled content in the requested range is static data.

The disabled generator shows the intended construction flow:

1. Initialize cached DES globals `old_rawkey0`, `old_rawkey1`, `saltbits`, and `old_salt`.
2. Reorder S-box input bits into `u_sbox`, then combine pairs of S-boxes into four 12-bit-indexed `m_sbox` rows.
3. Invert the DES initial permutation and final permutation into byte-oriented OR masks.
4. Invert PC-1 key permutation and PC-2 compression permutation into 7-bit OR-mask tables.
5. Invert the P-box and produce `psbox` masks for applying the P permutation after `m_sbox` lookup.
6. Dump the generated arrays as `static const` initializers.

The active runtime flow is visible in `des.c`:

1. `des_setkey()` reads the raw 64-bit key, uses `key_perm_maskl/r` to apply PC-1, rotates the 28-bit halves according to `key_shifts`, and uses `comp_maskl/r` to build 16 encryption and decryption subkeys.
2. `do_des()` uses `ip_maskl/r` to apply the initial block permutation.
3. Each DES round expands the right half with shifts/masks, applies salt and the current subkey, indexes `m_sbox`, then combines those S-box bytes with `psbox` to produce the P-permuted round function output.
4. `do_des()` uses `fp_maskl/r` to apply the final permutation before returning the output halves.

## State And Data Effects

- The active tables are immutable after compilation and have no direct side effects.
- The tables drive mutation in `des.c` state: `des_setkey()` fills `en_keysl`, `en_keysr`, `de_keysl`, and `de_keysr`; `do_des()` mutates local left/right block halves through DES rounds.
- `key_perm_mask*` and `comp_mask*` are part of key-schedule state derivation. A single wrong mask changes every later encryption or password hash for affected keys.
- `ip_mask*`, `m_sbox`, `psbox`, and `fp_mask*` are part of block-transform state derivation. They are performance data, but semantically they encode core DES permutations/substitution.
- The disabled generator refers to mutable globals and `bits32`/`bits8` tables defined in `des.c`; because it is excluded by `#if 0`, those references do not affect compiled state.

## Dependencies

- `sources/uclibc-ng/libcrypt/des.c` includes this file directly with `#include "des_tables.c"`, so these `static const` symbols are private to that C translation unit.
- Types `u_int32_t` and `u_char` come from system headers included by `des.c`, especially `<sys/types.h>`.
- The disabled generator depends on `bits32`, `bits8`, `old_rawkey0`, `old_rawkey1`, `saltbits`, and `old_salt` from `des.c`, plus `printf`/`size_t` if the generator/dumper block were re-enabled in a standalone generation build.
- Runtime users depend on `key_shifts`, `en_keysl/en_keysr`, `de_keysl/de_keysr`, and `saltbits` in `des.c`.
- `m_sbox` is only half of the round-function table path. Runtime round output also requires `psbox[4][256]`, which begins after this chunk.

## Risks And Invariants

- The numeric table contents are the algorithm. Treating the arrays as incidental generated noise is risky: any changed value can silently break DES compatibility.
- The active file is not independently compiled in the usual path; it is included inside `des.c`. Moving it to normal compilation would require changing linkage and declarations.
- The disabled generator contains another `des_init(void)` with the same name as active `des.c`'s `des_init(void)`. Re-enabling the block inside the normal build would collide with, or replace assumptions from, the active initializer.
- Index widths are fixed by callers: `ip_mask*` and `fp_mask*` require 8 rows of 256 entries; key and compression masks require 8 rows of 128 entries; `m_sbox` requires 4 rows of 4096 entries. Caller shifts and masks assume exactly those dimensions.
- `key_perm_mask*` intentionally ignore parity bits by indexing only seven bits from each input byte. The repeated zero patterns in some mask rows are expected, not dead data.
- The chunk ends inside the `m_sbox` initializer. Syntax, table completeness, and full round-function semantics cannot be validated from this chunk alone.
- DES and traditional `crypt(3)` are legacy cryptographic mechanisms. The table code must preserve compatibility, but it should not be interpreted as modern password-hashing guidance.

## Unresolved Cross-Chunk References

- Lines 4482-4495 contain the remaining initializer values and closing braces for `m_sbox`.
- `psbox[4][256]`, required with `m_sbox` in each DES round, starts at line 4496 and is outside this chunk.
- The rest of `des.c` contains public-facing `crypt_des()` behavior, salt parsing, output encoding, and caller-visible error handling; those paths are outside this chunk.
- The original generation workflow is only partially visible. The disabled block can regenerate tables, but any build-system or maintainer process that produced the checked-in constants is outside this chunk.


### chunk_a92553287bb6_0002 lines 4482-4758

# Chunk Research: chunk_a92553287bb6_0002

Source path: `sources/uclibc-ng/libcrypt/des_tables.c`
Line range: 4482-4758

## Scope

This chunk covers the end of the static DES lookup data in `des_tables.c`. Lines 4482-4495 finish the fourth `m_sbox[4][4096]` initializer, and lines 4496-4758 define the complete `static const u_int32_t psbox[4][256]` table. The file is included directly by `sources/uclibc-ng/libcrypt/des.c`, so these `static const` symbols are compiled into that translation unit rather than exported as standalone APIs.

## APIs and Data Surface

- `m_sbox[4][4096]`: the chunk begins in the final rows of this 4-by-4096 byte lookup table and closes its initializer. Each entry is a compact 8-bit value used as an index into `psbox`; the surrounding file generated it from pairs of DES S-boxes with reordered input bits.
- `psbox[4][256]`: this chunk defines all four 256-entry 32-bit permutation/S-box output tables. Each table maps the compressed `m_sbox` byte to a 32-bit DES round-function contribution with the P-box permutation already applied.
- There are no functions, macros, or exported declarations in this range. The usable API is purely read-only table data consumed by `do_des()` in `des.c`.

## Control Flow

There is no executable control flow inside the chunk. Runtime control flow reaches this data through `do_des()`:

1. `do_des()` expands the right half of the DES block into `r48l` and `r48r`.
2. It applies the active salt bits and XORs the round subkey words.
3. It performs four grouped S-box/P-box lookups:
   `psbox[0][m_sbox[0][r48l >> 12]]`,
   `psbox[1][m_sbox[1][r48l & 0xfff]]`,
   `psbox[2][m_sbox[2][r48r >> 12]]`,
   and `psbox[3][m_sbox[3][r48r & 0xfff]]`.
4. The four 32-bit values are ORed to form the DES round `f` value before the Feistel swap.

The `m_sbox` table supplies the index normalization and S-box substitution; `psbox` supplies the final 32-bit bit placement for the DES P permutation.

## State

- The tables in this chunk are immutable process-global `static const` data.
- They do not maintain mutable state and do not depend on initialization at runtime in the current checked-in form.
- Because `des_tables.c` is included from `des.c`, symbol visibility is limited to that compilation unit.
- Runtime mutable DES state lives outside this chunk in `des.c`: `en_keysl`, `en_keysr`, `de_keysl`, `de_keysr`, `saltbits`, `old_salt`, `old_rawkey0`, and `old_rawkey1`.

## Dependencies

- Depends on `u_int32_t` and `u_char` typedefs supplied by headers included before `des_tables.c` in `des.c` (`sys/types.h` and related system headers).
- Semantically depends on DES S-box and P-box definitions shown earlier in the disabled generator section of `des_tables.c`.
- Consumed by `do_des()` in `sources/uclibc-ng/libcrypt/des.c`.
- Indirectly affects public crypt entry points in `des.c`: `setkey()`, `encrypt()`, and `__des_crypt()`, because each ultimately calls DES round logic that uses these tables.

## Risks and Edge Cases

- Table integrity is critical: a single incorrect constant changes DES output while still compiling cleanly. There is no local checksum, generation-time assertion, or runtime validation in this chunk.
- Index safety depends on cross-table shape. `m_sbox` entries must stay within `0..255`; `psbox` has exactly 256 entries per group. The chunk does not enforce this contract.
- The table values encode DES bit numbering and P-box placement. Porting or regenerating them with different endian assumptions or bit-order conventions would silently break compatibility with traditional DES `crypt(3)` hashes.
- The implementation uses table lookups keyed by secret-dependent round data. That is standard for this legacy DES implementation but is not constant-time on cache-based architectures.
- `des.c` comments note reentrancy problems in surrounding mutable state. This chunk is read-only and reentrant by itself, but it participates in a non-reentrant DES implementation.

## Unresolved Cross-Chunk References

- Earlier chunks define the beginnings of `m_sbox` and all other generated tables: `ip_maskl`, `ip_maskr`, `fp_maskl`, `fp_maskr`, `key_perm_maskl`, `key_perm_maskr`, `comp_maskl`, and `comp_maskr`.
- The disabled generator earlier in `des_tables.c` explains how `m_sbox` and `psbox` are generated from `sbox`, `pbox`, and `bits32`; this chunk only contains generated output.
- `do_des()` in `des.c` is the main behavioral consumer and should be reviewed with these tables to understand full DES round semantics.
- Public API behavior and input encoding are outside this chunk in `__des_crypt()`, `setkey()`, and `encrypt()`.

