# Research: sources/nasm/zlib/crc32.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_9fdccb58a266_0001: lines 1-4187
- chunk_4a04c14c5600_0002: lines 4188-8371
- chunk_4f8f3483b828_0003: lines 8372-9446

## Synthesized Findings

### chunk_9fdccb58a266_0001 lines 1-4187

# Chunk Research: chunk_9fdccb58a266_0001

Source path: `sources/nasm/zlib/crc32.h`
Line range: 1-4187

## Scope

This chunk is the opening 4,187-line slice of zlib's generated CRC-32 table header. The file comment says it is generated automatically by `crc32.c`; it is included by `sources/nasm/zlib/crc32.c` only in the static-table build, when `DYNAMIC_CRC_TABLE` is not defined.

The chunk contains immutable C table initializers and preprocessor selection logic. It has no functions, loops, assignments, or runtime control flow of its own. The visible data covers:

- The base reflected CRC-32 byte table `crc_table`.
- The endian-swapped word table `crc_big_table` for `W == 8` and `W == 4`.
- Complete braid tables for `N == 1` and `N == 2`, each with `W == 8` and `W == 4` variants.
- The beginning of the `N == 3`, `W == 8` braid tables.

The requested range ends in the middle of the `N == 3`, `W == 8` `crc_braid_big_table` initializer. The closing braces, remaining rows, `W == 4` alternative for `N == 3`, later `N == 4..6` tables, the closing `#endif` for `#ifdef W`, and `x2n_table` are outside this chunk.

## APIs And Data Defined

The exported surface is a set of `local const` arrays whose names are consumed directly by `crc32.c`:

- `local const z_crc_t FAR crc_table[]` at lines 5-57: 256 entries for byte-at-a-time reflected CRC-32 updates.
- `local const z_word_t FAR crc_big_table[]` under `#ifdef W`: a 256-entry byte-swapped table for big-endian word processing. Lines 63-149 define the 64-bit `W == 8` representation, and lines 153-205 define the 32-bit `W == 4` representation.
- `local const z_crc_t FAR crc_braid_table[][256]`: little-endian braid tables selected by `N` and `W`. In this chunk, complete variants are visible for `N == 1`, `N == 2`, and the `N == 3`, `W == 8` branch.
- `local const z_word_t FAR crc_braid_big_table[][256]`: big-endian braid tables selected by `N` and `W`. Complete variants are visible for `N == 1` and `N == 2`; the `N == 3`, `W == 8` variant starts at line 3707 and is incomplete at the chunk boundary.

The arrays are generated for the CRC polynomial used by `crc32.c` (`POLY 0xedb88320`). They are not a standalone public API like `get_crc_table()`, but they form the static backing data for the exported zlib CRC functions when dynamic table construction is disabled.

## Control Flow

There is no runtime control flow in this header. The only control flow is compile-time selection:

1. `crc_table` is always declared in this generated header.
2. `#ifdef W` gates all word and braid tables. If `crc32.c` does not define `W`, only the base byte table and later `x2n_table` are relevant.
3. `#if W == 8` selects 64-bit `z_word_t` tables; the `#else /* W == 4 */` branches select 32-bit tables.
4. Separate `#if N == 1`, `#if N == 2`, and `#if N == 3` blocks expose exactly one braid-table set for the configured braid count.

The runtime CRC path in `crc32.c` uses this data as follows:

- Byte-prefix and tail processing indexes `crc_table[(crc ^ byte) & 0xff]`.
- Big-endian word processing uses `crc_big_table`.
- Braided processing in `crc32_z()` indexes `crc_braid_table[k][byte]` for little-endian words and `crc_braid_big_table[k][byte]` for big-endian words, with `k` ranging over the selected word width.
- `crc_word()` and `crc_word_big()` combine braid results using the base and big-endian tables.

## State And Data Model

All state in this chunk is immutable compile-time data. There are no mutable globals here; the dynamic-table build in `crc32.c` declares mutable arrays with the same names and fills them through `make_crc_table()`.

The data model is table-driven CRC arithmetic:

- `crc_table` maps one byte plus the low CRC byte to the next reflected CRC state.
- `crc_big_table` stores the byte-swapped form needed when processing the most-significant byte first in big-endian word paths.
- `crc_braid_table` and `crc_braid_big_table` store precomputed CRC effects for interleaved "braids" of machine words. `N` is the number of parallel braids, and `W` is the bytes per word.
- For `W == 8`, each selected braid table has eight 256-entry rows. For `W == 4`, each selected braid table has four 256-entry rows.

Because `crc32.c` sets the default `N` to 5 and chooses `W` from platform/configuration, much of this chunk is conditional data that compiles out for any one build. The generated header intentionally carries many `N` and `W` combinations so a single checked-in header supports static tables for multiple configurations.

## Dependencies

This chunk depends on definitions supplied by the includer, not by this header:

- `local`, `FAR`, `z_crc_t`, `Z_U4`, `Z_U8`, and related zlib types/macros come from `zutil.h` and `zconf.h` before `crc32.c` includes `crc32.h`.
- `z_word_t`, `W`, and `N` are established in `crc32.c` before the include. `W` is normally 8 on `__x86_64__` and `__aarch64__`, otherwise 4 when a 32-bit type is available; `N` defaults to 5 unless `Z_TESTN` overrides it.
- The table contents are generated by `make_crc_table()` and `braid()` in `crc32.c` when compiled with `MAKECRCH`.
- Runtime consumers are the static-table branches of `crc32_z()`, `crc_word()`, `crc_word_big()`, `crc32_combine*()`, and `get_crc_table()` in `crc32.c`.

The header is not independently compilable: it assumes the includer has already chosen valid `N` and `W` values and provided all storage-class/type macros.

## Risks And Review Notes

- This is generated arithmetic data. Manual edits are high risk because a single wrong constant can silently corrupt CRC results while still compiling cleanly.
- The line range ends inside an initializer. Any analysis or tooling that treats this chunk as standalone C will see unbalanced braces and preprocessor conditionals.
- `N`/`W` branch structure must stay synchronized with `crc32.c`. `crc32.c` allows `N` in 1..6 and `W` in 4 or 8; static builds need matching table blocks for every supported combination.
- The default runtime configuration (`N == 5`) is not covered by this chunk. This chunk still matters for test builds or platform overrides that select `N == 1`, `N == 2`, or partially visible `N == 3`.
- `crc_big_table` and `crc_braid_big_table` encode byte order assumptions used by big-endian paths. Replacing them with little-endian rows, changing literal widths, or truncating 64-bit entries would break big-endian CRC calculation.
- Static and dynamic builds must remain numerically identical. If `crc32.c`'s generator logic changes, this generated header must be regenerated rather than patched by hand.

## Unresolved Cross-Chunk References

- Lines after 4187 complete the `N == 3`, `W == 8` `crc_braid_big_table` row that starts at line 4138, then add the remaining rows of that table.
- Later chunks provide the `N == 3`, `W == 4` branch, all `N == 4`, `N == 5`, and `N == 6` branches, the close of the outer `#ifdef W`, and `x2n_table`.
- `x2n_table`, outside this chunk, is required by CRC combine operations and is generated by the same `make_crc_table()` path.
- The generator and runtime semantics are in `sources/nasm/zlib/crc32.c`; this header only contains generated constants, so any behavioral change must be evaluated against that source.


### chunk_4a04c14c5600_0002 lines 4188-8371

# Chunk Research: chunk_4a04c14c5600_0002

Source path: `sources/nasm/zlib/crc32.h`
Line range: 4188-8371

## Chunk Scope

This chunk is generated table data for zlib's rapid CRC-32 implementation. It contains no callable functions, macros, loops, or branches beyond preprocessor structure inherited from surrounding lines. The visible data belongs to `local const` table initializers guarded by braid-count and word-size conditions:

- Lines 4188-4395 finish a `local const z_word_t FAR crc_braid_big_table[][256]` initializer from the preceding `#if N == 3` / `#if W == 8` arm.
- Lines 4397-4817 contain the `#else /* W == 4 */` arm for `N == 3`, including `crc_braid_table[][256]` and `crc_braid_big_table[][256]`.
- Lines 4823-6357 cover the `#if N == 4` block for both `W == 8` and `W == 4`, with paired `crc_braid_table` and `crc_braid_big_table` arrays.
- Lines 6361-7895 cover the `#if N == 5` block for both `W == 8` and `W == 4`, also with paired `crc_braid_table` and `crc_braid_big_table` arrays.
- Lines 7899-8371 start the `#if N == 6` / `#if W == 8` block, including the complete visible `crc_braid_table[][256]` initializer and the beginning of its `crc_braid_big_table[][256]` initializer.

## APIs And Data Exports

The chunk does not define public API functions. Its exported surface is compile-unit-local table data:

- `crc_braid_table[][256]`: arrays of `z_crc_t` CRC residues for braided CRC processing. The first dimension is inferred from the initializer count for the active `N` branch.
- `crc_braid_big_table[][256]`: companion arrays of `z_word_t` values. In the `W == 8` arms the values are visibly shifted into high word positions, e.g. many constants have trailing zero bytes such as `0xa19017e800000000`.

All declarations use `local const ... FAR`, so linkage, const placement, and memory model behavior depend on macros/types defined outside this chunk. The table names repeat in mutually exclusive preprocessor arms, relying on `N` and `W` to select exactly one compatible definition at compile time.

## Control Flow

There is no runtime control flow in the chunk. Runtime behavior is data-driven elsewhere: CRC update code will index these arrays by byte values and braid lane positions.

Compile-time control flow visible in this chunk is:

- `#else /* W == 4 */` at line 4397 closes the `W == 8` table variant for `N == 3` and starts the `W == 4` variant.
- `#endif` pairs at lines 4819-4821 close the `N == 3` branch.
- `#if N == 4` begins at line 4823 and selects one of the `W == 8` or `W == 4` variants.
- `#if N == 5` begins at line 6361 with the same word-size split.
- `#if N == 6` begins at line 7899; only its `W == 8` branch is visible before the chunk ends.

The correctness of the duplicated symbol names depends on the outer preprocessor conditions being mutually exclusive.

## State And Invariants

The chunk defines immutable static state only. Important invariants visible from the initializer shape:

- Each inner table is intended to contain 256 entries, matching byte-indexed CRC table lookup.
- The first initializer element of many sub-tables is `0x00000000` or `0x0000000000000000`, consistent with a zero byte/lane residue.
- `crc_braid_table` uses 32-bit-looking `z_crc_t` constants, while `crc_braid_big_table` uses `z_word_t` constants whose width depends on `W`.
- Table groups must remain synchronized: for a selected `N`/`W` arm, the consumer expects the number of braid lanes and the lane ordering to match the generated CRC algorithm.

Because this file is generated automatically by `crc32.c`, manual edits to individual constants would be high risk and hard to validate by inspection.

## Dependencies

Visible dependencies:

- Types/macros: `z_crc_t`, `z_word_t`, `local`, `const`, and `FAR`.
- Preprocessor configuration: `N` selects braid count; `W` selects word size (`W == 8` versus `W == 4`).
- Source-generation contract: header comment outside the chunk states the file is generated by `crc32.c`; this chunk's table layout depends on that generator.

External but not visible in this chunk:

- CRC update routines that include this header and index `crc_braid_table` / `crc_braid_big_table`.
- Definitions of the CRC polynomial, endian handling, and braid-combine algorithm used to generate these constants.
- The opening declaration for the partial table at line 4188 and the closing declaration/preprocessor structure for the partial `N == 6` table after line 8371.

## Risks

- Truncation risk: the chunk starts and ends in the middle of table initializers. Any chunk merge must preserve preceding and following constants exactly.
- Configuration risk: repeated symbol names compile only because the `N`/`W` preprocessor arms are exclusive. Wrong `N` or `W` definitions could expose missing or duplicate definitions.
- Width risk: the `crc_braid_big_table` constants must match `z_word_t`; `W == 8` arms require a 64-bit-capable `z_word_t`, while `W == 4` arms use narrower-looking constants.
- Data integrity risk: the tables are generated numerical data. Formatting, value, row-order, or comma changes can silently corrupt CRC output.
- Maintenance risk: reviewing line-level changes is difficult because most of the chunk is dense constant data with no semantic names per row.

## Unresolved Cross-Chunk References

- The declaration that begins the `crc_braid_big_table` active at line 4188 is before this chunk, so the first visible constants cannot be independently tied to their sub-table index without the previous chunk.
- The `N == 6` / `W == 8` `crc_braid_big_table` initializer continues after line 8371, so this chunk does not show its full 256-entry first row or the remaining rows.
- Consumers of `crc_braid_table` and `crc_braid_big_table` are not present in this chunk; their expected indexing order, endian assumptions, and lane-count use must be confirmed from the source file that includes this generated header.
- The final `#endif` closure for the outer `#ifdef W` and the later `x2n_table` are outside this line range.


### chunk_4f8f3483b828_0003 lines 8372-9446

# Chunk Research: chunk_4f8f3483b828_0003

Source path: `sources/nasm/zlib/crc32.h`
Line range: 8372-9446

## Scope and Position

This chunk covers the tail of the `N == 6` generated CRC table section in `crc32.h`. The file header identifies the entire header as generated automatically by `crc32.c`, and the visible content here is static lookup data for rapid CRC calculation rather than hand-written control logic.

The chunk begins in the middle of a 64-bit table initializer and ends at the final `x2n_table` declaration. It crosses a preprocessor branch boundary:

- Lines 8372-9009 continue and close `crc_braid_big_table` for the `N == 6`, `W == 8` branch.
- Lines 9011-9437 cover the `#else /* W == 4 */` branch and its generated `crc_braid_table` and `crc_braid_big_table` declarations.
- Lines 9439-9446 define `x2n_table`, which is outside the closed `W`/`N` table conditionals visible at lines 9433-9437.

## APIs and Data Exposed

The chunk contributes these internal static table symbols:

- `local const z_word_t FAR crc_braid_big_table[][256]`: in the `W == 8` branch, this chunk contains the continuation and closing rows of the table that starts before line 8372. Values are 64-bit-looking constants with the CRC word in the high portion and trailing zeroes, matching the big-endian word table format used elsewhere in this generated header.
- `local const z_crc_t FAR crc_braid_table[][256]`: in the `W == 4` branch beginning at line 9013, this chunk defines a generated table of 32-bit CRC values. The first visible row begins with `0x00000000, 0x81256527, ...`; subsequent rows provide alternate braid lanes for the same `N == 6` configuration.
- `local const z_word_t FAR crc_braid_big_table[][256]`: in the same `W == 4` branch beginning at line 9223, this chunk defines the companion big-word table, but with 32-bit constants because `W == 4`.
- `local const z_crc_t FAR x2n_table[]`: at lines 9439-9446, this chunk defines 32 precomputed CRC operator constants used to advance or combine CRCs by powers of two byte counts.

All of these symbols use zlib-style qualifiers/types already established outside the chunk: `local`, `const`, `FAR`, `z_crc_t`, and `z_word_t`. The tables have internal linkage semantics implied by `local`; they are not public header APIs by themselves, but they are compiled into consumers that include this generated header.

## Control Flow

There is no runtime control flow in this chunk. Its only control structure is compile-time selection through preprocessor directives inherited from earlier lines:

- The chunk is within `#if N == 6`.
- Lines 8372-9009 are still under `#if W == 8`.
- Line 9011 switches to `#else /* W == 4 */`.
- Lines 9433-9437 close the visible nested conditionals before `x2n_table`.

Runtime CRC code outside this header will select from these tables by indexing into the arrays. The chunk itself performs no branching, looping, or function calls.

## State and Invariants

The state represented here is immutable compile-time state:

- Every braid table row is expected to contain exactly 256 CRC-derived constants, one for each possible byte value.
- The number of rows in the braid tables must match the `N == 6` braid configuration. The chunk shows six-lane data split across the `crc_braid_table` and `crc_braid_big_table` declarations, with row starts and closures distributed across chunk boundaries.
- `crc_braid_table` stores CRC-width values (`z_crc_t`).
- `crc_braid_big_table` stores word-width values (`z_word_t`), with the representation depending on `W`.
- `x2n_table` stores a fixed sequence of powers-of-two CRC shift/combine operators and is independent of the `N == 6` braid table branch once the preceding conditionals close.

Because these are generated tables, correctness depends on exact literal values, ordering, row lengths, and preprocessor nesting. A single altered constant or missing delimiter can silently produce incorrect CRC results or a compile-time initializer error.

## Dependencies

Visible and inferred dependencies in this chunk:

- Generated source dependency: the header is generated by `crc32.c`, so manual edits risk diverging from the generator.
- Type and macro dependencies: `local`, `FAR`, `z_crc_t`, and `z_word_t` must be defined by the including zlib CRC implementation context before this header is included.
- Configuration dependencies: `N` and `W` determine which branch is compiled. This chunk specifically contributes data for `N == 6` with both `W == 8` and `W == 4`.
- Algorithmic dependency: external CRC update/combine code must know the row ordering, endian/word representation, and table dimensions expected by these declarations.
- Cross-file dependency: the source lives under `sources/nasm/zlib/`, so NASM's vendored zlib integration likely consumes this generated header through its bundled `crc32.c` or equivalent zlib source.

## Risks

- Generated-data drift: editing this header directly instead of regenerating from `crc32.c` can make the generated tables inconsistent with the generator and with other zlib copies.
- Boundary risk: the chunk begins mid-initializer. A per-chunk reader cannot validate the full first `crc_braid_big_table` declaration or row count without preceding lines.
- Preprocessor nesting risk: the correctness of the branch layout depends on `#if N == 6`, `#if W == 8`, and the matching `#endif`s outside and inside this chunk. Mis-merging adjacent chunks could incorrectly place `x2n_table` inside a conditional.
- Literal integrity risk: CRC tables are dense constants with no semantic names per entry. Typographical errors are hard to audit visually and may only surface as CRC mismatches on specific inputs.
- Portability risk: `z_word_t` size must match the selected `W` branch. The `W == 8` branch uses 64-bit-shaped constants, while the `W == 4` branch uses 32-bit constants.
- Compile-time size risk: these large `const` arrays increase object size. This is intentional for speed, but downstream builds may conditionally include or exclude braid support based on zlib configuration.

## Unresolved Cross-Chunk References

- The declaration that line 8372 belongs to starts before this chunk at line 8321; validating the complete `W == 8` `crc_braid_big_table` requires the previous chunk.
- The opening `#if N == 6` and `#if W == 8` appear before this chunk at lines 7899 and 7901; this chunk only shows the branch transition and closing directives.
- The external runtime users of `crc_braid_table`, `crc_braid_big_table`, and `x2n_table` are not visible in this header chunk. They should be in the zlib CRC implementation source that includes `crc32.h`.
- The generator logic in `crc32.c` is not visible here, so the exact derivation of each constant and expected row count must be confirmed against that source or by full-file generated-table validation.

