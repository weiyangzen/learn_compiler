# Research: sources/newlib-cygwin/newlib/libc/iconv/ccs/big5.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_9e16e00fc0aa_0001: lines 1-4643
- chunk_a3b4ec60cf3d_0002: lines 4644-9354
- chunk_cdaa78661227_0003: lines 9355-12615

## Synthesized Findings

### chunk_9e16e00fc0aa_0001 lines 1-4643

# Chunk Research: chunk_9e16e00fc0aa_0001

Source: `sources/newlib-cygwin/newlib/libc/iconv/ccs/big5.c`
Line range: 1-4643

## Scope

This chunk covers the start of the generated Big5 coded character set table for Newlib iconv. It includes the file-level enable guards and headers, the complete speed-optimized Big5-to-UCS table `to_ucs_speed_big5[]`, and the first part of the size-optimized Big5-to-UCS table `to_ucs_size_big5[]`. The chunk ends in the middle of the size-optimized payload for range `0xE5A1 - 0xE5FE`; reverse UCS-to-Big5 tables and the final `_iconv_ccs_big5` descriptor are outside this chunk.

## APIs And Entry Points

- `to_ucs_speed_big5[]`: a `static const __uint16_t` table compiled when `ICONV_TO_UCS_CCS_BIG5` is defined and `TABLE_USE_SIZE_OPTIMIZATION` is not defined.
- `to_ucs_size_big5[]`: a `static const __uint16_t` table compiled when both `ICONV_TO_UCS_CCS_BIG5` and `TABLE_USE_SIZE_OPTIMIZATION` are defined. This chunk includes its header/range directory and data through line 4643 only.
- Compile-time gates:
  - `ccsbi.h` may define `ICONV_TO_UCS_CCS_BIG5` from `_ICONV_FROM_ENCODING_BIG5`.
  - `ccs.h` defines `TABLE_USE_SIZE_OPTIMIZATION` when `PREFER_SIZE_OVER_SPEED` or `__OPTIMIZE_SIZE__` is set.
- No callable functions are defined in this chunk. The arrays are data APIs consumed indirectly by the CCS/iconv table interpreter and by the final `iconv_ccs_t` descriptor later in the file.

## Control Flow

- File inclusion is conditional. The body after `#include "ccsbi.h"` is compiled only if either `ICONV_TO_UCS_CCS_BIG5` or `ICONV_FROM_UCS_CCS_BIG5` is enabled.
- For Big5-to-UCS conversion, one of two mutually exclusive table layouts is compiled:
  - Speed layout: direct two-level indexing data in `to_ucs_speed_big5[]`.
  - Size layout: compact range metadata plus concatenated mapping payload in `to_ucs_size_big5[]`.
- The speed table starts with a heading block. Entries for Big5 lead-byte blocks either contain `INVBLK` for absent blocks or an array index such as `0x0100`, `0x0200`, and so on. Later 256-entry blocks contain UCS code points or `INVALC`.
- The speed table covers blocks 162 through 250, with skipped/invalid blocks represented by sentinel entries. It closes at line 2964 and its guard closes at line 2966.
- The size table starts at line 2975 with:
  - `0x00B0` ranges.
  - `0x0000` unranged codes.
  - `0x37A1` as first unranged code index.
  - A range directory of triples: first Big5 code, last Big5 code, payload array index.
- After the range directory, the size table stores mapping payloads labeled by Big5 ranges, for example `0xDB40 - 0xDB7E`, `0xDFA1 - 0xDFFE`, and `0xE540 - 0xE57E`. The requested chunk ends inside this payload before the array and preprocessor section close.

## State And Data Model

- All persistent state is static generated data:
  - Big5 codes are represented as 16-bit values.
  - UCS results are represented as 16-bit code points in `__uint16_t`.
  - `INVALC` (`0xFFFF`) marks invalid code entries.
  - `INVBLK` (`0xFFFF`) marks empty blocks in speed-optimized heading/block tables.
- The speed table data model is block-indexed:
  - The heading block maps high-byte/block positions to offsets into the same array.
  - Each block is effectively a fixed 256-slot lookup table.
  - Valid slots contain UCS values; invalid slots use `INVALC`.
- The size table data model is range-indexed:
  - Header fields describe the number of ranges and where payloads begin.
  - Range triples map contiguous Big5 ranges to a payload offset.
  - Payloads then contain UCS values in code-order for those ranges.
- The table contains some explicit `0xFFFD` replacement-character mappings as real conversion results, distinct from `INVALC`/`INVBLK` sentinel values.

## Dependencies

- Local headers:
  - `ccsbi.h` controls whether built-in Big5 conversion table pieces are compiled.
  - `ccs.h` defines `iconv_ccs_t`, table layout constants, optimization selectors, and sentinel values.
  - `ccsnames.h` provides the `ICONV_CCS_BIG5` name used later by the descriptor outside this chunk.
- System/Newlib headers:
  - `<_ansi.h>` and `<sys/types.h>` provide `__uint16_t`.
  - `<sys/param.h>` is pulled in by the generated table file and supporting CCS headers.
- External consumers outside this chunk interpret `TABLE_SPEED_OPTIMIZED` and `TABLE_SIZE_OPTIMIZED` layouts. This chunk only provides the raw data for Big5-to-UCS conversion.

## Risks And Edge Cases

- The source is generated and explicitly says not to edit it. Manual changes risk corrupting offsets, range lengths, or sentinel placement.
- Offset consistency is critical:
  - Speed-table heading entries must point to the correct block starts.
  - Size-table range directory offsets must match the later payload positions.
  - The chunk boundary is inside `to_ucs_size_big5[]`, so this chunk alone cannot validate final size-table closure or all offsets.
- `0xFFFF` has two sentinel roles (`INVALC` and `INVBLK`) depending on table position. Consumers must interpret it in context.
- `0xFFFD` is a valid mapped UCS replacement character in the generated data, not the same as invalid sentinel `0xFFFF`.
- The table uses 16-bit UCS values. Any conversion behavior involving Unicode code points outside the BMP is not represented in this table format.
- Compile-time optimization selection changes both memory layout and lookup algorithm expectations. Passing a size table to speed-table lookup logic, or the inverse, would produce incorrect conversions.

## Unresolved Cross-Chunk References

- `to_ucs_size_big5[]` continues after line 4643 and closes at line 5083; the remainder of its payload and final guard are outside this chunk.
- UCS-to-Big5 tables `from_ucs_speed_big5[]` and `from_ucs_size_big5[]` start later in the file and are not covered here.
- The final `_iconv_ccs_big5` descriptor at the end of the file wires the selected tables into `iconv_ccs_t`; this chunk references the tables it will use but does not contain the descriptor.
- The actual lookup routines that consume speed-optimized and size-optimized CCS table layouts are outside `big5.c`.


### chunk_a3b4ec60cf3d_0002 lines 4644-9354

# Chunk Research: chunk_a3b4ec60cf3d_0002

Source path: `sources/newlib-cygwin/newlib/libc/iconv/ccs/big5.c`
Line range: 4644-9354

## Scope

This chunk is a generated data slice of Newlib's built-in Big5 CCS tables. It starts in the middle of the `to_ucs_size_big5[]` initializer, crosses the declaration and full body of `from_ucs_speed_big5[]`, and ends in the middle of the `from_ucs_size_big5[]` initializer.

There are no hand-written conversion functions in this range. Runtime behavior is provided by generic table code in `sources/newlib-cygwin/newlib/libc/iconv/ces/table.c`; this chunk supplies static `__uint16_t` lookup data and build-configuration boundaries for that generic code.

## APIs And Data Defined

- Lines 4644-5083 finish the visible tail of `static const __uint16_t to_ucs_size_big5[]`, the size-optimized Big5-to-UCS table that began before this chunk at line 2976.
- Lines 5085-5093 close the size-optimized `ICONV_TO_UCS_CCS_BIG5` block and open the speed-optimized `ICONV_FROM_UCS_CCS_BIG5` block.
- Lines 5095-8398 define the complete `static const __uint16_t from_ucs_speed_big5[]` array, guarded by `ICONV_FROM_UCS_CCS_BIG5 && !TABLE_USE_SIZE_OPTIMIZATION`.
- Lines 8400-8408 close the speed table block and open the size-optimized UCS-to-Big5 block.
- Lines 8410-9354 define the beginning of `static const __uint16_t from_ucs_size_big5[]`, guarded by `ICONV_FROM_UCS_CCS_BIG5 && TABLE_USE_SIZE_OPTIMIZATION`; the array continues after this chunk.

The visible table formats are:

- `to_ucs_size_big5[]`: range payload entries mapping Big5 code ranges to UCS values. This chunk begins inside the `0xE5A1-0xE5FE` range payload, then covers later Big5 ranges including `0xE640-0xF9D5`, and closes the array.
- `from_ucs_speed_big5[]`: speed table with a 256-entry heading block keyed by the high byte of a UCS-2 code. Non-empty heading entries point to 256-entry blocks; `INVBLK` marks an absent block and `INVALC` marks an unmappable code point.
- `from_ucs_size_big5[]`: compact table header followed by range triples and range payloads. The header declares `0x0235` range records, `0x02F3` unranged records, and first unranged index `0x45C8`. The visible range list begins at `0x02C7-0x02CB` and proceeds through many symbol, kana, bopomofo, and CJK ranges. The visible range payloads begin at line 8982 and end mid-range for `0x56BC-0x56CD`.

## Control Flow

This chunk contains no executable control flow. Its data is selected at compile time by preprocessor configuration:

- For Big5-to-UCS with size optimization, `_iconv_ccs_big5` later points at `to_ucs_size_big5[]`.
- For UCS-to-Big5 without size optimization, `_iconv_ccs_big5` later points at `from_ucs_speed_big5[]`.
- For UCS-to-Big5 with size optimization, `_iconv_ccs_big5` later points at `from_ucs_size_big5[]`.

At runtime, `table_init_from_ucs()` or `table_init_to_ucs()` finds the built-in Big5 descriptor, stores the table pointer plus its optimization type in `iconv_ccs_desc_t`, and conversion calls dispatch to `find_code_speed()` or `find_code_size()`.

For `from_ucs_speed_big5[]`, `find_code_speed()` indexes the heading block with `code >> 8`, rejects `INVBLK`, then indexes `(code & 0x00FF) + block_offset`. For `from_ucs_size_big5[]` and `to_ucs_size_big5[]`, `find_code_size()` binary-searches the range triples first, then the unranged pairs if present.

## State And Data Effects

- The arrays are `static const`; they have no mutable state and perform no direct memory, file, or I/O effects.
- State changes occur only when generic conversion code reads these arrays and advances caller-owned input/output buffer pointers.
- `from_ucs_speed_big5[]` and `from_ucs_size_big5[]` return 16-bit Big5 code units. Generic table conversion writes them as two output bytes, high byte first.
- `to_ucs_size_big5[]` returns 16-bit UCS values for two-byte Big5 input. `INVALC` entries cause the generic converter to report an invalid character.
- `0xFFFD` appears both as a mapped Unicode replacement character in some table payloads and as an actual lookup key/value in the Big5 mapping data. It must not be confused with `INVALC`, which is `0xFFFF`.

## Dependencies

- `ccs.h` defines `INVALC`, `INVBLK`, `TABLE_SIZE_OPTIMIZED`, `TABLE_SPEED_OPTIMIZED`, and the size-table indexes (`RANGES_NUM_INDEX`, `UNRANGED_NUM_INDEX`, `FIRST_UNRANGED_INDEX_INDEX`, `FIRST_RANGE_INDEX`).
- `ccsbi.h` declares `_iconv_ccs_big5`; `ccsbi.c` registers it in the global built-in CCS table list.
- `ccsnames.h` supplies the `ICONV_CCS_BIG5` encoding name used by the descriptor outside this chunk.
- `sources/newlib-cygwin/newlib/libc/iconv/ces/table.c` interprets these tables through `table_init_from_ucs()`, `table_init_to_ucs()`, `table_convert_from_ucs()`, `table_convert_to_ucs()`, `find_code_speed()`, and `find_code_size()`.
- Correct inclusion depends on build macros: `ICONV_TO_UCS_CCS_BIG5`, `ICONV_FROM_UCS_CCS_BIG5`, and `TABLE_USE_SIZE_OPTIMIZATION`, the latter derived from `PREFER_SIZE_OVER_SPEED` or `__OPTIMIZE_SIZE__`.

## Risks And Invariants

- Numeric ordering is critical. Size-optimized range triples and unranged pairs must remain sorted for `find_code_size()` binary search to work.
- Range payload offsets must match the advertised array indexes. A shifted value in any preceding range corrupts all subsequent mappings without causing a compile error.
- The chunk begins and ends mid-array content. Local validation cannot prove the complete `to_ucs_size_big5[]` or `from_ucs_size_big5[]` layout without adjacent chunks.
- `INVBLK` and `INVALC` both expand to `0xFFFF` but have different table-layout meanings: empty heading block versus invalid code entry.
- The speed table assumes exactly 256 heading entries and 256-entry data blocks. Any missing or extra initializer in `from_ucs_speed_big5[]` changes high-byte block alignment.
- The source is generated and explicitly says not to edit it. Manual edits risk divergence from the generator's authoritative mapping data.

## Unresolved Cross-Chunk References

- Lines before 4644 contain the start of `to_ucs_size_big5[]`, its header, all range triples, and earlier range payloads. This chunk cannot independently verify its declared range count or first payload offset.
- Lines after 9354 contain the remainder of the `0x56BC-0x56CD` `from_ucs_size_big5[]` payload, later range payloads, all unranged UCS-to-Big5 pairs, and the array close.
- The final `_iconv_ccs_big5` descriptor is outside this chunk at the end of the file; it is the public object that exposes these static arrays to the iconv table subsystem.
- The generation source for Big5 mappings is not visible here, so Unicode/Big5 mapping correctness can only be treated as generated table data, not independently derived.


### chunk_cdaa78661227_0003 lines 9355-12615

# Chunk Research: chunk_cdaa78661227_0003

Source path: `sources/newlib-cygwin/newlib/libc/iconv/ccs/big5.c`  
Line range: 9355-12615

## Scope

This chunk is the final portion of the generated Big5 CCS table file. It starts in the middle of the `from_ucs_size_big5[]` initializer and continues through the end of that size-optimized UCS-to-Big5 table, then defines the exported `_iconv_ccs_big5` descriptor used by Newlib iconv to locate the built-in Big5 conversion tables.

The chunk is data-heavy and contains no executable conversion routine of its own. Runtime behavior is supplied by the shared table conversion code in `sources/newlib-cygwin/newlib/libc/iconv/ces/table.c`, while this chunk provides mapping payloads and descriptor wiring.

## APIs And Exported Symbols

- `from_ucs_size_big5[]` is a `static const __uint16_t` table that began before this chunk under:
  - `#if defined (ICONV_FROM_UCS_CCS_BIG5) && defined (TABLE_USE_SIZE_OPTIMIZATION)`
  - Its header, range metadata, and early range mappings are outside this chunk.
- `_iconv_ccs_big5` is the only exported symbol visible in this chunk:
  - Type: `const iconv_ccs_t`.
  - Fields set here:
    - `TABLE_VERSION_1`
    - `ICONV_CCS_BIG5`
    - `TABLE_16BIT`
    - UCS-to-Big5 optimization kind and table pointer.
    - Big5-to-UCS optimization kind and table pointer.
  - It conditionally points at one of `from_ucs_size_big5`, `from_ucs_speed_big5`, or `NULL` for UCS-to-Big5.
  - It conditionally points at one of `to_ucs_size_big5`, `to_ucs_speed_big5`, or `NULL` for Big5-to-UCS.

The descriptor is registered elsewhere through `_iconv_ccs[]` in `ccsbi.c`, and the extern declaration is generated in `ccsbi.h`.

## Table Layout In This Chunk

The first part of the chunk continues the range-value payload for `from_ucs_size_big5[]`. The size-optimized table format is defined by `ccs.h`:

- index 0: number of ranges
- index 1: number of unranged code pairs
- index 2: first unranged pair index
- from index 3: triples of `range_left`, `range_right`, and payload array index
- after the range metadata: contiguous mapping values for each range
- after the range payloads: sorted unranged `(UCS, Big5)` pairs

Within this chunk:

- Line 9355 is the final two values for the preceding range `0x56BC-0x56CD`, whose comment starts before this chunk. This is a cross-chunk boundary inside one range payload.
- Lines 9356-11817 contain range mapping payloads for 478 range comments visible in this chunk, beginning with `0x56DA-0x56EB` and ending with `0xFF3F-0xFF5D`.
- Lines 11818-12573 contain the `Unranged codes (565 codes)` section visible in this chunk. Each entry is a sorted UCS code point paired with the Big5 code emitted for that UCS input.
- Line 12574 closes `from_ucs_size_big5[]`.
- Line 12576 closes the `ICONV_FROM_UCS_CCS_BIG5 && TABLE_USE_SIZE_OPTIMIZATION` preprocessor block.
- Lines 12582-12612 define `_iconv_ccs_big5`.
- Line 12614 closes the outer Big5 CCS inclusion guard.

`INVALC` appears throughout the range payload. In this table context it is the invalid-code marker `0xFFFF`, so a range can preserve dense indexing while marking individual Unicode code points as unmappable to Big5.

## Control Flow

There is no ordinary branch or loop in this chunk, but compile-time control flow is important:

- If neither `ICONV_TO_UCS_CCS_BIG5` nor `ICONV_FROM_UCS_CCS_BIG5` is defined, the whole file content is excluded.
- If UCS-to-Big5 and `TABLE_USE_SIZE_OPTIMIZATION` are enabled, this chunk contributes the tail of `from_ucs_size_big5[]` and the descriptor points `_iconv_ccs_big5.from_ucs` at it with `TABLE_SIZE_OPTIMIZED`.
- If UCS-to-Big5 is enabled without size optimization, the descriptor points at `from_ucs_speed_big5[]`, which is defined earlier in the file.
- If UCS-to-Big5 is disabled, the descriptor's `from_ucs` pointer is `NULL`.
- The same pattern is used for Big5-to-UCS through `to_ucs_size_big5[]`, `to_ucs_speed_big5[]`, or `NULL`.

At runtime, `table_init_from_ucs()` or `table_init_to_ucs()` searches `_iconv_ccs[]` by encoding name and copies the relevant pointer and optimization type into an `iconv_ccs_desc_t`. Conversion then dispatches to `find_code_size()` for these size-optimized tables or `find_code_speed()` for speed-optimized tables.

For the size-optimized UCS-to-Big5 table completed here, `find_code_size()` binary-searches the range triples first. If the requested UCS code falls inside a range, it indexes the range payload at `range_index + code - range_left`. If no range matches, it binary-searches the unranged `(code, value)` pairs. `INVALC` results are reported as invalid characters by the caller.

## State

All state in this chunk is static, immutable table data:

- `from_ucs_size_big5[]` is file-local and read-only.
- `_iconv_ccs_big5` is a global constant descriptor.

No mutable globals, heap allocations, locks, file descriptors, or conversion state are introduced here. Per-conversion mutable state is allocated by the shared table CES handlers outside this file.

The semantic state carried by the table is the Big5 repertoire mapping:

- Range payloads encode many UCS-to-Big5 mappings compactly.
- `INVALC` placeholders encode unmappable points inside otherwise dense ranges.
- Unranged pairs encode sparse mappings outside the dense range set, including punctuation, compatibility characters, and high Unicode compatibility/CJK code points.

## Dependencies

This chunk depends on definitions and data outside the line range:

- `ccs.h` supplies:
  - `iconv_ccs_t`
  - `TABLE_VERSION_1`
  - `TABLE_16BIT`
  - `TABLE_SIZE_OPTIMIZED`
  - `TABLE_SPEED_OPTIMIZED`
  - `INVALC`
  - size-table index constants consumed by shared lookup code.
- `ccsnames.h` maps `ICONV_CCS_BIG5` to the Big5 encoding name constant.
- `ccsbi.h` controls whether `ICONV_TO_UCS_CCS_BIG5` and `ICONV_FROM_UCS_CCS_BIG5` are defined from configured encodings and declares `_iconv_ccs_big5`.
- Earlier chunks of this same file define:
  - `to_ucs_speed_big5[]`
  - `to_ucs_size_big5[]`
  - `from_ucs_speed_big5[]`
  - the header, range directory, and early payload for `from_ucs_size_big5[]`.
- `ccsbi.c` includes `_iconv_ccs_big5` in the global built-in CCS list when the Big5 macros are enabled.
- `ces/table.c` contains the conversion algorithms that interpret these arrays.

## Risks

- The line range begins inside an array payload, so a chunk-only review cannot validate the full `from_ucs_size_big5[]` header values against the actual count and offsets of every range and unranged pair.
- Size-optimized tables rely on strict internal consistency: range metadata, payload indices, sorted range order, sorted unranged pairs, and `FIRST_UNRANGED_INDEX_INDEX` must agree. A single wrong value can cause incorrect conversion or an out-of-bounds table read in the shared lookup routine.
- The descriptor casts array addresses with `(__uint16_t *)&array`, discarding `const` through the cast even though the destination struct field is `const __uint16_t *`. This is consistent with generated files in this directory but is type-awkward.
- Some comments in the descriptor say "speed-optimized table" for size-optimized Big5-to-UCS pointer selection. That appears to be a generated comment mismatch, not a behavioral bug, because the selected optimization enum is `TABLE_SIZE_OPTIMIZED`.
- The table encodes only 16-bit UCS values. The shared converter rejects `in > 0xFFFF`, so supplementary Unicode code points cannot be represented through this CCS table.
- Duplicate or ambiguous Unicode-to-Big5 mappings cannot be evaluated from this chunk alone; generated data may choose one representative Big5 code where the reverse table has multiple equivalent or compatibility mappings.

## Unresolved Cross-Chunk References

- The beginning of `from_ucs_size_big5[]` at lines 8410-9354 is needed to validate:
  - range count `0x0235`
  - unranged count `0x02F3`
  - first unranged index `0x45C8`
  - all range triples that point into payload values in this chunk.
- The range `0x56BC-0x56CD` starts before this chunk and ends at line 9355, so its full mapping cannot be reviewed from this chunk alone.
- The speed-optimized UCS-to-Big5 table and both Big5-to-UCS tables are referenced by `_iconv_ccs_big5` but defined earlier.
- The actual encoding-name values behind `ICONV_CCS_BIG5` and the built-in registration order are outside this file in generated support headers/source.
- Correctness against Big5 standards or vendor mapping policy requires the table-generation source or upstream mapping data, which is not visible in this chunk.

