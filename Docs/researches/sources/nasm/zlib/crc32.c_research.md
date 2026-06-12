# Research: sources/nasm/zlib/crc32.c

## Purpose
This zlib source computes CRC-32 checksums, exposes table access, supports combining CRCs, and can generate `crc32.h` tables when compiled with `MAKECRCH`. It includes NASM-local changes that make some 64-bit combine helpers `static`.

## Important APIs/Data Structures
Public APIs include `get_crc_table`, `crc32_z`, `crc32`, `crc32_combine`, `crc32_combine_gen`, and `crc32_combine_op`. Internal helpers include `byte_swap`, `multmodp`, `x2nmodp`, `make_crc_table`, `braid`, `crc_word`, and `crc_word_big`. Important data structures are `crc_table`, `crc_big_table`, `crc_braid_table`, `crc_braid_big_table`, `x2n_table`, and `once_t` for dynamic table initialization.

## Control Flow
Configuration selects braid count `N`, word size `W`, optional dynamic table generation, optional ARM CRC instructions, and optional table-header generation. `crc32_z` returns zero for null buffers, preconditions the CRC, then either uses ARM CRC32 instructions, braided word-at-a-time processing with endian-specific paths, or byte-at-a-time fallback. It postconditions the CRC before returning. Combine helpers multiply by powers of x modulo the reflected CRC polynomial to merge stream checksums.

## Dependencies
It includes `zutil.h` for zlib integer and export types and optionally includes generated `crc32.h` unless `DYNAMIC_CRC_TABLE` is set. It can use C11 atomics for thread-safe one-time table generation and AArch64 inline assembly when `__ARM_FEATURE_CRC32` is available.

## Integration Points
This file is the CRC backend for NASM's embedded zlib. `get_crc_table` is explicitly documented as usable by assembly CRC implementations and as a way to force dynamic table initialization before multithreaded use.

## Risks
Dynamic table generation is only thread-safe with atomics; without atomics, callers must initialize before concurrent CRC use. The source contains duplicated statements in the no-atomics `test_and_set` declaration and in the ARM batch pointer advance, which deserve caution if this copy is patched. Architecture-specific paths depend on compile flags rather than runtime CPU detection.

## Test/Build Signals
Strong signals include zlib CRC test vectors, combine equivalence tests, builds with static and dynamic tables, `MAKECRCH` regeneration of `crc32.h`, and platform builds for both `W=4` and `W=8` paths.
