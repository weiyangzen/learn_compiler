# Research: sources/newlib-cygwin/newlib/libc/iconv/ccs/cns11643_plane14.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_297b269f1d14_0001: lines 1-4861
- chunk_70b08ba338a9_0002: lines 4862-10373
- chunk_c6b591430647_0003: lines 10374-10763

## Synthesized Findings

### chunk_297b269f1d14_0001 lines 1-4861

# Chunk Research: chunk_297b269f1d14_0001

Source path: `sources/newlib-cygwin/newlib/libc/iconv/ccs/cns11643_plane14.c`
Line range: 1-4861

## Scope

This chunk is the opening generated portion of the Newlib iconv CCS table file for `cns11643_plane14`. It starts with the generated-file banner, includes the CCS dependency headers, opens the outer conditional for `ICONV_TO_UCS_CCS_CNS11643_PLANE14` or `ICONV_FROM_UCS_CCS_CNS11643_PLANE14`, and then defines table data for both conversion directions.

The requested range contains all of the `cns11643_plane14 -> UCS` tables:

- `to_ucs_speed_cns11643_plane14[]`, guarded by `ICONV_TO_UCS_CCS_CNS11643_PLANE14 && !TABLE_USE_SIZE_OPTIMIZATION`, lines 21-2403.
- `to_ucs_size_cns11643_plane14[]`, guarded by `ICONV_TO_UCS_CCS_CNS11643_PLANE14 && TABLE_USE_SIZE_OPTIMIZATION`, lines 2411-4002.

It also contains the beginning of the reverse speed table:

- `from_ucs_speed_cns11643_plane14[]`, guarded by `ICONV_FROM_UCS_CCS_CNS11643_PLANE14 && !TABLE_USE_SIZE_OPTIMIZATION`, starting at line 4011 and continuing past this chunk.

The chunk ends inside `from_ucs_speed_cns11643_plane14[]`, around the data for `Block 103, Array index 0x1900`. It does not include the end of that array, the reverse size-optimized table, or the final `iconv_ccs_t` descriptor.

## APIs And Data Defined

- The chunk has no functions. Its API surface is generated `static const __uint16_t` table data selected by preprocessor macros.
- `to_ucs_speed_cns11643_plane14[]` is a 16-bit speed-optimized lookup table advertised as 36,864 bytes. It begins with a 256-entry heading block. Valid heading entries hold offsets such as `0x0100`, `0x0200`, and so on; empty high-byte blocks are marked with `INVBLK`.
- The speed table body is organized into 256-entry blocks labeled in comments, for example `Block 34, Array index 0x0100`, through the final visible `to_ucs_speed` closure before line 2405. Body entries map CNS11643 plane 14 two-byte codes to UCS-2 values, with unmapped slots marked by `INVALC`.
- `to_ucs_size_cns11643_plane14[]` is a 16-bit size-optimized lookup table advertised as 12,822 bytes. Its header values are `0x00DE` ranges, `0x01A6` unranged codes, and first unranged code index `0x15BF`.
- The size table stores a sorted range list of triples shaped as `first code, last code, array index`, followed by dense mapping data for those ranges and then explicit unranged `code,value` pairs. This layout matches the generic `find_code_size()` helper's expectations in `iconv/ces/table.c`.
- `from_ucs_speed_cns11643_plane14[]` starts the reverse UCS-to-CNS11643 plane 14 speed table advertised as 42,496 bytes. The visible heading block maps UCS high-byte groups beginning around `0x4E00` to block offsets, then the body maps UCS-2 code points back to CNS11643 plane 14 code values.
- The arrays depend on marker macros `INVALC` and `INVBLK`, both defined as `0xFFFF` in `ccs.h`. In context, `INVBLK` means an absent 256-code block in speed tables; `INVALC` means an individual unmapped code.

## Control Flow

This chunk has no executable control flow. Runtime conversion is table-driven through shared iconv CES code.

For CNS11643 plane 14 to UCS conversion, the later file descriptor `_iconv_ccs_cns11643_plane14` points `to_ucs` at either `to_ucs_speed_cns11643_plane14` or `to_ucs_size_cns11643_plane14`, depending on `TABLE_USE_SIZE_OPTIMIZATION`. `table_init_to_ucs()` in `sources/newlib-cygwin/newlib/libc/iconv/ces/table.c` finds that descriptor by name, copies the table pointer and optimization kind into an `iconv_ccs_desc_t`, and `table_convert_to_ucs()` uses either `find_code_speed()` or `find_code_size()`.

For UCS to CNS11643 plane 14 conversion, this chunk only supplies the beginning of the speed table. When speed optimization is selected, the later descriptor points `from_ucs` at `from_ucs_speed_cns11643_plane14`; `table_convert_from_ucs()` then calls `find_code_speed()`. The complete table and descriptor are outside this range.

The speed-table lookup shape is two-level: `find_code_speed()` reads `tblp[code >> 8]` as a block offset, rejects `INVBLK`, then returns `tblp[(code & 0x00FF) + idx]`. The size-table lookup shape is binary search over range triples, with a fallback binary search over unranged pairs.

## State And Data Effects

- The arrays are immutable static data. The chunk allocates no memory, mutates no state, and performs no I/O.
- The data affects iconv state indirectly when `table_init_to_ucs()` or `table_init_from_ucs()` stores a selected array pointer in an `iconv_ccs_desc_t`.
- Conversion state is otherwise stateless for these table handlers: `table_get_mb_cur_max()` reports `bits / 8`, so this 16-bit CCS consumes or emits two bytes per mapped character.
- Valid mappings return UCS-2 values or CNS11643 plane 14 codes. `INVALC` results are treated by `table_convert_to_ucs()` and `table_convert_from_ucs()` as `ICONV_CES_INVALID_CHARACTER`.
- Output byte order for reverse table conversion is big-endian CCS byte order: `table_convert_from_ucs()` writes the high byte first and then the low byte.

## Dependencies

- `ccsbi.h` controls whether this file contributes any data at all. It defines `ICONV_TO_UCS_CCS_CNS11643_PLANE14` for `_ICONV_FROM_ENCODING_EUC_TW` and `ICONV_FROM_UCS_CCS_CNS11643_PLANE14` for `_ICONV_TO_ENCODING_EUC_TW`, unless external CCS tables are enabled.
- `ccs.h` supplies `iconv_ccs_t`, `iconv_ccs_desc_t`, table type constants, optimization constants, and sentinel values `INVALC`/`INVBLK`.
- `ccsnames.h` supplies `ICONV_CCS_CNS11643_PLANE14`, the descriptor name used by the table-based CES lookup.
- `ccsbi.c` includes `_iconv_ccs_cns11643_plane14` in the built-in CCS registry when either direction macro is enabled.
- `ces/table.c` is the main generic consumer of this data through `table_init_to_ucs()`, `table_init_from_ucs()`, `table_convert_to_ucs()`, `table_convert_from_ucs()`, `find_code_speed()`, and `find_code_size()`.
- The broader EUC-TW CES path depends on CNS11643 plane tables as component CCS mappings; this chunk contributes only plane 14 table data, not EUC-TW byte-sequence parsing.

## Risks And Invariants

- This file is generated and explicitly says not to edit it. Manual edits risk breaking generated table alignment or making regeneration overwrite local changes.
- Speed tables require the heading-block offsets to match the body block positions exactly. A shifted value, removed item, or extra item can silently redirect every lookup in a high-byte block.
- Size tables require sorted, non-overlapping ranges and a correct `FIRST_UNRANGED_INDEX_INDEX` value. The visible `0x15BF` first-unranged index must match the actual position of the unranged `code,value` pairs.
- `INVBLK` and `INVALC` share the numeric value `0xFFFF` but have different structural meanings. Treating every `0xFFFF` uniformly during validation can miss block-level versus code-level corruption.
- The visible reverse table is incomplete in this chunk. Any validation of `from_ucs_speed_cns11643_plane14[]` must include later chunks before checking array size, block count, or descriptor reachability.
- Values are 16-bit. `table_convert_from_ucs()` rejects UCS values above `0xFFFF`, so mappings in this generated table cannot represent supplementary-plane Unicode code points.
- Compile-time macro selection changes which array is linked. Testing only speed builds misses `to_ucs_size_cns11643_plane14[]`; testing only size builds misses the speed tables visible here.
- The final descriptor later in the file casts array addresses to `__uint16_t *` despite the arrays being `static const __uint16_t`. Consumers treat them read-only, but the cast hides constness at the type boundary.

## Unresolved Cross-Chunk References

- `from_ucs_speed_cns11643_plane14[]` continues after line 4861 and closes at line 6756; the rest of its mappings and final structural validity are outside this chunk.
- `from_ucs_size_cns11643_plane14[]` starts later at line 6769 and is not visible here.
- `_iconv_ccs_cns11643_plane14`, the descriptor that exposes these arrays to the built-in CCS registry, is at the end of the file and outside this chunk.
- The outer `#if` opened near the top is closed only at the end of the file, outside this range.
- The generated source data or generator script that produced the CNS11643 plane 14 mappings is not visible here, so individual mapping correctness cannot be proven from this chunk alone.


### chunk_70b08ba338a9_0002 lines 4862-10373

# Chunk Research: chunk_70b08ba338a9_0002

Source: `sources/newlib-cygwin/newlib/libc/iconv/ccs/cns11643_plane14.c`
Line range: 4862-10373

## Scope and Structure

This chunk is entirely generated iconv table data for the CNS 11643 plane 14 coded character set. It begins in the middle of the `from_ucs_speed_cns11643_plane14[]` initializer and continues into the `from_ucs_size_cns11643_plane14[]` initializer. There is no executable function body in this range; behavior is provided by the common iconv CCS table consumers that interpret these arrays.

Within this range:

- Lines 4862-6756 continue and finish `from_ucs_speed_cns11643_plane14[]`, the UCS-to-CNS speed-optimized reverse mapping table.
- Lines 6758-6767 close the non-size-optimized `ICONV_FROM_UCS_CCS_CNS11643_PLANE14` conditional and open the size-optimized reverse mapping conditional.
- Lines 6768-10373 start `from_ucs_size_cns11643_plane14[]` and include its header, all range descriptors, all range payload values, and a large prefix of the unranged key/value pairs.

## APIs and Data Exposed

This chunk contributes data to two internal static arrays:

- `from_ucs_speed_cns11643_plane14[]`: compiled when `ICONV_FROM_UCS_CCS_CNS11643_PLANE14` is defined and `TABLE_USE_SIZE_OPTIMIZATION` is not defined. Entries are `__uint16_t` values used to map UCS code points to CNS plane 14 two-byte codes. `INVBLK` and `INVALC` sentinel values come from the shared CCS infrastructure included outside this chunk.
- `from_ucs_size_cns11643_plane14[]`: compiled when both `ICONV_FROM_UCS_CCS_CNS11643_PLANE14` and `TABLE_USE_SIZE_OPTIMIZATION` are defined. Its header in this chunk is `0x00C5` ranges, `0x0D04` unranged codes, and first unranged code index `0x0658`.

The public descriptor `_iconv_ccs_cns11643_plane14` is outside this chunk, but it later selects one of these arrays as the UCS-to-CNS mapping table depending on the same macros.

## Control Flow

There is no local branching or call control flow. The meaningful control flow is preprocessor selection:

- The speed table segment is active only for from-UCS conversion without `TABLE_USE_SIZE_OPTIMIZATION`.
- The size table segment is active only for from-UCS conversion with `TABLE_USE_SIZE_OPTIMIZATION`.

Runtime lookup control is external. The speed form is structured as a heading-block/direct-index table. In the visible part, blocks 104-160 cover array indices `0x1A00` through `0x5200`; each block is a 256-entry page of UCS low-byte offsets containing either CNS code values or `INVALC`.

The size form is structured as metadata followed by range lookup data and then unranged pairs:

- Range descriptors at lines 6775-6971 list contiguous UCS ranges and payload offsets.
- Range payloads at lines 6973-7388 provide mapped CNS values for those ranges, with `INVALC` for holes inside a declared range.
- Unranged key/value pairs start at line 7389 and continue past this chunk boundary. Each visible pair uses the comment `Array index: 0x0658` and stores `UCS, CNS` values in ascending UCS order.

## State and Invariants

All state in this chunk is immutable table state: `static const __uint16_t` data. There are no mutable globals, no allocation, and no local side effects.

Important structural invariants visible here:

- Speed-table block comments advance monotonically from block 104/array index `0x1A00` through block 160/array index `0x5200`.
- Size-table metadata must remain consistent with the body: `0x00C5` means 197 range descriptors; `0x0D04` means 3332 unranged code values; `0x0658` is the first index used by the unranged section.
- Size-table range descriptor indices point into the following payload region, for example descriptors begin at index `0x0003` and payload ranges begin at `0x0252`.
- Unranged entries are stored as two-word pairs (`UCS`, `cns11643_plane14`). This chunk ends mid-list at `0x9656,0x3436`; continuation is required from the next chunk.

## Dependencies

This chunk depends on declarations and macros established outside the line range:

- `__uint16_t` from system/newlib headers.
- `INVBLK`, `INVALC`, table format constants, and lookup semantics from `ccsbi.h`/`ccs.h`.
- Compile-time selectors `ICONV_FROM_UCS_CCS_CNS11643_PLANE14` and `TABLE_USE_SIZE_OPTIMIZATION`.
- The final `iconv_ccs_t` descriptor later in the file, which publishes whichever reverse table is compiled.

Data dependencies are bidirectional with the other mapping tables in the same file: the reverse mappings here should correspond to the plane14-to-UCS mappings in the earlier `to_ucs_*` tables.

## Risks

- Because this is generated positional data, inserting, deleting, or reordering any initializer value can corrupt many mappings without producing a compiler error.
- The chunk starts and ends inside table initializers. Reviewing it alone cannot prove array opening, closing, macro guards, or final descriptor wiring are correct.
- The size-optimized table relies on compact metadata counts and offsets. Any mismatch between `0x00C5`, `0x0D04`, `0x0658`, descriptors, payloads, and continuation data can break binary-search or offset-based lookup logic in shared CCS code.
- `INVALC` entries are intentional holes. Treating them as missing-data bugs without comparing against the source generator/specification would be risky.
- The file is marked generated; manual edits would likely be overwritten and may diverge from generated tables for related encodings.

## Unresolved Cross-Chunk References

- The declaration and heading block for `from_ucs_speed_cns11643_plane14[]` start before line 4862, so chunk 1 is needed to confirm the table header, early blocks, and macro guard opening.
- The `from_ucs_size_cns11643_plane14[]` unranged-pair list continues after line 10373 into chunk 3, and the closing brace/`#endif` for that table are not in this chunk.
- The final `_iconv_ccs_cns11643_plane14` descriptor that selects `from_ucs_speed_cns11643_plane14` or `from_ucs_size_cns11643_plane14` is in chunk 3.
- Cross-checking one-to-one consistency with `to_ucs_speed_cns11643_plane14[]` and `to_ucs_size_cns11643_plane14[]` requires data from chunk 1 and the earlier part of this file.


### chunk_c6b591430647_0003 lines 10374-10763

# Chunk Research: chunk_c6b591430647_0003

Source path: `sources/newlib-cygwin/newlib/libc/iconv/ccs/cns11643_plane14.c`
Line range: 10374-10763

## Scope

This chunk is the final slice of the generated CNS 11643 plane 14 CCS table source. Lines 10374-10722 close the `from_ucs_size_cns11643_plane14[]` data array for the size-optimized UCS-to-CNS11643-plane14 direction. Lines 10730-10760 define the exported built-in CCS descriptor `_iconv_ccs_cns11643_plane14`, and lines 10724 and 10762 close the surrounding conditional compilation regions.

The range is almost entirely generated constant data. It contains no functions and no direct runtime logic, but the descriptor is the public entry point that lets the iconv table backend discover this encoding when either `ICONV_FROM_UCS_CCS_CNS11643_PLANE14` or `ICONV_TO_UCS_CCS_CNS11643_PLANE14` is compiled in.

## APIs And Data Defined

- The visible tail of `from_ucs_size_cns11643_plane14[]` contains 348 unranged UCS-to-CCS mapping pairs, from `0x9659 -> 0x3434` at line 10374 through `0x9FA5 -> 0x6177` at line 10721.
- Every visible mapping line is commented with `Array index: 0x0658`, which is the table header's first-unranged-code index defined earlier in the same array. The comment is therefore a section marker for the unranged pair list, not a unique per-line index.
- The mapped UCS code points are high BMP CJK-related characters, including ranges around U+96xx through U+9Fxx. The encoded values are 16-bit CNS11643 plane 14 code values such as `0x3434`, `0x5D71`, `0x623F`, and `0x6177`.
- The chunk closes the size-optimized table under `#if defined (ICONV_FROM_UCS_CCS_CNS11643_PLANE14) && defined (TABLE_USE_SIZE_OPTIMIZATION)`.
- The exported descriptor `_iconv_ccs_cns11643_plane14` has type `const iconv_ccs_t` and initializes these fields in order: `TABLE_VERSION_1`, `ICONV_CCS_CNS11643_PLANE14`, `TABLE_16BIT`, the UCS-to-CCS optimization type and pointer, then the CCS-to-UCS optimization type and pointer.
- For UCS-to-CCS conversion, the descriptor selects `from_ucs_size_cns11643_plane14` with `TABLE_SIZE_OPTIMIZED` when size optimization is enabled, `from_ucs_speed_cns11643_plane14` with `TABLE_SPEED_OPTIMIZED` otherwise, or `NULL` when the from-UCS direction is not compiled.
- For CCS-to-UCS conversion, the descriptor similarly selects `to_ucs_size_cns11643_plane14`, `to_ucs_speed_cns11643_plane14`, or `NULL` depending on `ICONV_TO_UCS_CCS_CNS11643_PLANE14` and `TABLE_USE_SIZE_OPTIMIZATION`.

## Control Flow

There is no executable control flow inside this chunk. Runtime behavior is indirect:

1. `ccsbi.c` conditionally adds `&_iconv_ccs_cns11643_plane14` to the global built-in CCS list when either plane 14 direction macro is enabled.
2. The table CES code looks up an encoding by comparing requested names against `_iconv_ccs[i]->name`.
3. For UCS-to-CCS conversion, the table backend reads the descriptor's `from_ucs_type` and `from_ucs` pointer; size-optimized tables are searched through the generic size-table lookup path.
4. For CCS-to-UCS conversion, the backend reads `to_ucs_type` and `to_ucs` and chooses the size or speed lookup path accordingly.
5. For 16-bit conversions, the backend emits or consumes two bytes per character after lookup succeeds.

The preprocessor branches in the descriptor are the only chunk-local selection mechanism. They are compile-time choices, not runtime branches.

## State And Data Effects

- The chunk defines immutable static table data and one immutable exported descriptor. It does not mutate state, allocate memory, perform I/O, or call other code.
- The descriptor controls which table pointer the iconv backend stores in its per-conversion CCS descriptor during initialization.
- A successful lookup using visible `from_ucs_size_cns11643_plane14[]` entries maps BMP Unicode scalar values in the visible U+9659-U+9FA5 span to CNS11643 plane 14 16-bit codes.
- If a visible mapping pair is wrong, the symptom appears later as incorrect encoded output for that Unicode character, or as a false invalid-character result if table ordering/format invariants are broken.
- If a descriptor branch selects `NULL` because a direction macro is absent, that conversion direction is intentionally unavailable through this built-in table.

## Dependencies

- The file includes `ccsbi.h`, `<_ansi.h>`, `<sys/types.h>`, `<sys/param.h>`, `ccs.h`, and `ccsnames.h` earlier in the file. This chunk depends on their definitions for `iconv_ccs_t`, `__uint16_t`, `TABLE_VERSION_1`, `TABLE_16BIT`, `TABLE_SIZE_OPTIMIZED`, `TABLE_SPEED_OPTIMIZED`, and `ICONV_CCS_CNS11643_PLANE14`.
- The descriptor depends on table symbols defined in earlier chunks of this same file: `to_ucs_speed_cns11643_plane14[]`, `to_ucs_size_cns11643_plane14[]`, `from_ucs_speed_cns11643_plane14[]`, and `from_ucs_size_cns11643_plane14[]`.
- The visible unranged pairs depend on the size-optimized table header and range list defined before this chunk, including the counts and `First unranged code index` value.
- Consumers depend on `ccsbi.c` for registration in `_iconv_ccs[]` and on `newlib/libc/iconv/ces/table.c` for the generic lookup and byte emission/consumption paths.
- The conditional compilation contract depends on build macros `ICONV_FROM_UCS_CCS_CNS11643_PLANE14`, `ICONV_TO_UCS_CCS_CNS11643_PLANE14`, and `TABLE_USE_SIZE_OPTIMIZATION`.

## Risks And Invariants

- This is generated data; manual edits risk corrupting an encoding table that has no local semantic checks.
- The size-optimized table format is positional. The earlier header says there are range records followed by an unranged pair list; changing, deleting, or inserting a visible pair without updating the earlier counts would desynchronize lookup.
- The visible unranged entries appear sorted by UCS code point. Size-table lookup code may rely on sorted data for efficient or correct search; preserving order is an important invariant.
- The descriptor casts array addresses to `(__uint16_t *)`, discarding `const` at the cast site even though the descriptor field is `const __uint16_t *`. This matches the generated pattern but would be risky if reused in a mutable API.
- The two comments on `to_ucs_size_cns11643_plane14` and `to_ucs_speed_cns11643_plane14` both say "speed-optimized table"; the first is misleading because the branch marks it `TABLE_SIZE_OPTIMIZED`. The initializer value is authoritative.
- If only one conversion direction is compiled, the descriptor still exists but one table pointer is `NULL`. Initialization code must avoid selecting an unavailable direction.
- The outer file is guarded by `#if defined (ICONV_TO_UCS_CCS_CNS11643_PLANE14) || defined (ICONV_FROM_UCS_CCS_CNS11643_PLANE14)`. A mismatch between `ccsbi.c` registration macros and this file's macros would create either missing symbols or unreachable tables.

## Unresolved Cross-Chunk References

- The beginning of `from_ucs_size_cns11643_plane14[]` is outside this chunk, so the exact range-count, unranged-count, and prior mapping entries must be verified there.
- The speed-optimized UCS-to-CCS table and both CCS-to-UCS tables are referenced by the descriptor but defined in earlier line ranges.
- The `ICONV_CCS_CNS11643_PLANE14` string/name value comes from `ccsnames.h`, not this chunk.
- The exact algorithms and assumptions of `find_code_size()` and `find_code_speed()` are outside this chunk; this report infers lookup behavior from the table backend's use of the optimization flags.
- The source generator and authoritative CNS11643 mapping data are not visible here, so mapping correctness can only be checked structurally within this chunk.

