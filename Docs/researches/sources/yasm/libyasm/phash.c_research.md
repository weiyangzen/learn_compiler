# Research: sources/yasm/libyasm/phash.c

## Purpose

`phash.c` provides Bob Jenkins public-domain hash functions adapted for Yasm: a 32-bit lookup hash and a 256-bit checksum update.

## Important APIs/Data Structures

The public functions are `phash_lookup()` and `phash_checksum()`. Internal macros `mix()` and `mixc()` avalanche state words. `ub4` is defined as `unsigned long` with explicit 32-bit masks in the lookup path.

## Control Flow

`phash_lookup()` initializes three state words from the golden ratio and caller seed, consumes 12-byte chunks, handles the final 0-11 bytes through switch fallthrough, mixes, and returns `c`. `phash_checksum()` starts from an eight-word caller state, consumes 32-byte chunks, mixes four times, folds the final 0-31 bytes, and writes the eight-word state back.

## Dependencies

The file includes `util.h` and `phash.h`; otherwise it is self-contained C.

## Integration Points

Hash-table or checksum users can seed repeated calls through the `level` or `state` parameters. The header comment warns these hashes are for lookup/change detection rather than cryptography.

## Risks

The checksum path shifts `unsigned char` values without the explicit `ub4` casts used in `phash_lookup()`, so integer promotion behavior should be watched on unusual platforms. Neither function is collision-resistant for hostile input.

## Test and Build Signals

Signals include stable hashes for fixed byte strings, identical results across endian architectures, HAMT or table consumers behaving consistently, and no cryptographic use cases depending on collision resistance.
