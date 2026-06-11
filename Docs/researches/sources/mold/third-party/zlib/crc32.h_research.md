# Research: sources/mold/third-party/zlib/crc32.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/mold/third-party/zlib/crc32.h`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/mold/third-party/zlib/crc32.h/chunk-f3b2f9ee4b58-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/mold/third-party/zlib/crc32.h/chunk-f3b2f9ee4b58-00002-of-00003_research.md` |
| 3 | 524288-591749 | `Docs/researches/chunks/sources/mold/third-party/zlib/crc32.h/chunk-f3b2f9ee4b58-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-f3b2f9ee4b58-00001-of-00003`

## `sources/mold/third-party/zlib/crc32.h`

**Purpose:** Generated lookup-table header for fast CRC-32 calculation in zlib. The visible chunk is almost entirely static constant table data produced by `crc32.c`, not hand-written logic.

**Important symbols/configuration:**
- `crc_table[]`: base 256-entry CRC lookup table using `z_crc_t`.
- `crc_big_table[]`: byte-order/word-oriented table selected when `W` is defined.
- `crc_braid_table[][256]`: braid/parallel CRC tables selected by `N`.
- `crc_braid_big_table[][256]`: big-endian or word-oriented braid companion tables.
- Preprocessor controls:
  - `#ifdef W`
  - `#if W == 8` vs `#else /* W == 4 */`
  - `#if N == 1`, `#if N == 2`, `#if N == 3`
- Uses `local`, `FAR`, `z_crc_t`, and `z_word_t`, all defined outside this chunk.

**Dependencies:** This header depends on zlib’s internal type and storage macros. It has no visible includes or functions. It is intended to be included from code that already defines the CRC configuration macros and zlib internal types.

**Integration role:** Provides precomputed constants so CRC update code can avoid recomputing polynomial reductions at runtime. The `W` and `N` switches let the same generated header support different word sizes and braid widths.

**Risks:**
- Generated data is large and fragile; manual edits risk silent checksum corruption.
- Correctness depends on `W`, `N`, `z_crc_t`, and `z_word_t` matching the consuming CRC implementation.
- The chunk ends mid-table, so this is only a partial view; final declarations and later `N` configurations are not visible here.
- Duplicate-looking tables are intentional variants for width/endian/braid settings, not obvious redundancy.

**Study notes:** Treat this as binary-tooling-relevant constant data. For behavior, study the generator `crc32.c` and the consuming CRC implementation rather than trying to reason from individual constants. The key review concern is configuration consistency, not algorithmic control flow inside this header.

### Chunk 2: `chunk-f3b2f9ee4b58-00002-of-00003`

## `sources/mold/third-party/zlib/crc32.h`

Partial view of an internal zlib CRC header containing generated/precomputed lookup tables for braided CRC-32 calculation variants. The visible code is almost entirely constant data, selected by preprocessor configuration.

Important symbols/configuration:
- `crc_braid_table[][256]`: `local const z_crc_t FAR` table of 256-entry CRC lookup rows.
- `crc_braid_big_table[][256]`: `local const z_word_t FAR` table, apparently the word-sized/big-endian companion table for the same braid configuration.
- Compile-time selectors:
  - `#if N == 4`, `#if N == 5`, `#if N == 6`
  - `#if W == 8` / `#else /* W == 4 */`
- Types/macros used but not defined in this chunk: `local`, `FAR`, `z_crc_t`, `z_word_t`, `N`, `W`.

Dependencies and integration role:
- This header depends on surrounding zlib CRC configuration defining the word width `W`, braid count `N`, storage qualifiers, and CRC integer types.
- The repeated symbol names are safe only because the preprocessor selects one mutually exclusive block for a given `N`/`W` combination.
- These tables are intended to be consumed by CRC implementation code that indexes by byte values; the chunk itself contains no functions or control flow.

Risks:
- Table correctness is critical: a single corrupted constant silently changes CRC results.
- Type width matters. Some `W == 8` tables use 64-bit-looking constants with high-order CRC values and zero low bits, so `z_word_t` must match expectations.
- Compile-time configuration must define exactly one supported `N`/`W` path; otherwise symbols may be missing or duplicated.
- Large constant tables increase `.rodata` size and can affect embedded/static builds.

Study notes:
- Treat this as generated data, not hand-authored algorithm logic.
- Review nearby code for how `N` and `W` are chosen before modifying.
- If validating changes, compare CRC outputs against known vectors rather than visually auditing table values.

### Chunk 3: `chunk-f3b2f9ee4b58-00003-of-00003`

## `sources/mold/third-party/zlib/crc32.h`

**Purpose:** Partial view of zlib’s CRC-32 lookup-table header. This chunk is almost entirely precomputed constants used by optimized CRC calculation paths, including word-size-specific “braid” tables and a small exponentiation table for CRC combination math.

**Important symbols/configuration:**
- `crc_braid_table[][256]`: `local const z_crc_t FAR` lookup tables selected under `#else /* W == 4 */`, so this visible branch is for 32-bit word processing.
- `crc_braid_big_table[][256]`: `local const z_word_t FAR` lookup tables for the same `W == 4` branch, apparently arranged for an alternate byte/word ordering.
- Earlier in the chunk, before `#else /* W == 4 */`, there are large 64-bit-looking constants ending in `00000000`, indicating another conditional table variant is being closed out.
- `x2n_table[]`: 32-entry `z_crc_t` table of powers/operators used after the conditional table blocks. Constants include the CRC-32 reflected polynomial value `0xedb88320`.

**Dependencies:** This header depends on macros/types defined elsewhere: `local`, `FAR`, `z_crc_t`, `z_word_t`, and the conditional macro `W`. The surrounding preprocessor structure is only partially visible, with several closing `#endif`s before `x2n_table`.

**Integration role:** These constants are consumed by CRC-32 implementation code, likely to avoid runtime table generation and accelerate block processing. Because they are `local const`, they are intended as internal translation-unit data rather than exported ABI symbols.

**Risks:** The file is table-driven and generated-looking; manual edits are high risk because a single wrong constant silently corrupts CRC output. The `W == 4` selection and separate “big” table make portability sensitive to compile-time configuration, word size, and byte ordering assumptions. The large static tables also affect binary `.rodata` size and cache behavior.

**Study notes:** Treat this as data, not algorithm source. To understand behavior, look for the consuming CRC loop that indexes `crc_braid_table`, `crc_braid_big_table`, and `x2n_table`. For verification, compare known CRC-32 vectors and CRC-combine behavior rather than inspecting constants manually.
