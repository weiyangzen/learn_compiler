# Research: sources/newlib-cygwin/newlib/libc/iconv/ccs/cns11643_plane2.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_fe966bf7be2c_0001: lines 1-4633
- chunk_fafcfbad0b1a_0002: lines 4634-9834
- chunk_4fcbe99c976f_0003: lines 9835-11948

## Synthesized Findings

### chunk_fe966bf7be2c_0001 lines 1-4633

# Chunk Research: chunk_fe966bf7be2c_0001

Source path: `sources/newlib-cygwin/newlib/libc/iconv/ccs/cns11643_plane2.c`
Line range: 1-4633

## Scope

This chunk is the opening portion of an automatically generated Newlib iconv CCS table source for `cns11643_plane2`, used by EUC-TW conversions. It includes the generated-file banner, `ccsbi.h`, the outer preprocessor gate for `ICONV_TO_UCS_CCS_CNS11643_PLANE2` or `ICONV_FROM_UCS_CCS_CNS11643_PLANE2`, and the local dependencies needed for built-in CCS table definitions.

The range contains complete definitions for both `cns11643_plane2 -> UCS` table variants:

- `to_ucs_speed_cns11643_plane2[]`, guarded by `ICONV_TO_UCS_CCS_CNS11643_PLANE2 && !TABLE_USE_SIZE_OPTIMIZATION`.
- `to_ucs_size_cns11643_plane2[]`, guarded by `ICONV_TO_UCS_CCS_CNS11643_PLANE2 && TABLE_USE_SIZE_OPTIMIZATION`.

The range also contains the beginning of the `UCS -> cns11643_plane2` speed table:

- `from_ucs_speed_cns11643_plane2[]`, guarded by `ICONV_FROM_UCS_CCS_CNS11643_PLANE2 && !TABLE_USE_SIZE_OPTIMIZATION`.

The requested range ends in the middle of `from_ucs_speed_cns11643_plane2[]`: it includes the heading block, complete blocks 79 through 97, and the first 31 data rows of block 98. The final data row of block 98 begins at line 4634 and is outside this chunk, so the chunk is not a syntactically complete C unit by itself.

## APIs And Data Defined

- `to_ucs_speed_cns11643_plane2[]` is a `static const __uint16_t` speed-optimized 16-bit lookup table. Its comment declares a 42,496-byte table, meaning 21,248 `__uint16_t` entries. The visible heading block maps high-byte-style block selectors to table offsets: many entries are `INVBLK`, while valid selectors point to offsets from `0x0100` through `0x5200`. Blocks 34 through 115 then provide 256-entry blocks of Unicode scalar values or `INVALC`.
- `to_ucs_size_cns11643_plane2[]` is a `static const __uint16_t` size-optimized table. Its comment declares a 15,798-byte table, meaning 7,899 `__uint16_t` entries. The header starts with `0x0052` ranges, `0x0000` unranged codes, and first unranged index `0x1EDB`, followed by range descriptors and compacted mapping payload values.
- `from_ucs_speed_cns11643_plane2[]` is a `static const __uint16_t` speed-optimized reverse mapping from UCS code ranges back to CNS 11643 plane 2 code values. This chunk includes only the early portion of the array: heading block, blocks 79-97, and part of block 98.
- `INVBLK` and `INVALC` are not defined here; they come from `ccs.h` as `0xFFFF`. In this file, `INVBLK` marks absent 256-entry blocks in speed tables, and `INVALC` marks absent individual character mappings inside a present block.
- The table values are 16-bit data, not functions. In to-UCS tables, non-sentinel values are UCS code points such as `0x4E42`, `0x5322`, or `0x9F98`. In from-UCS tables, non-sentinel values are encoded CNS code values such as `0x212B`, `0x3B6D`, or `0x6159`.

## Control Flow

There is no runtime control flow inside the chunk. The only control structure is compile-time selection through preprocessor gates:

1. `ccsbi.h` decides whether `ICONV_TO_UCS_CCS_CNS11643_PLANE2` and/or `ICONV_FROM_UCS_CCS_CNS11643_PLANE2` are enabled, primarily from EUC-TW build configuration macros.
2. `ccs.h` defines `TABLE_USE_SIZE_OPTIMIZATION` when size is preferred, including `PREFER_SIZE_OVER_SPEED` or `__OPTIMIZE_SIZE__`.
3. If to-UCS conversion is enabled, exactly one of the visible to-UCS arrays is compiled: the speed table without `TABLE_USE_SIZE_OPTIMIZATION`, or the compact range table with it.
4. If from-UCS conversion is enabled without size optimization, `from_ucs_speed_cns11643_plane2[]` begins compiling here, but its definition continues beyond the requested range.

At runtime, iconv table walkers use the selected table through the file's `iconv_ccs_t` descriptor, which is outside this chunk. For speed tables, consumers use the heading block to locate a 256-entry data block, then index within that block. For size tables, consumers use the range metadata and compact payload to find a mapping.

## State And Data Effects

- The chunk defines immutable static table data only. It allocates read-only conversion data in the object file when the corresponding feature macros select it.
- There is no mutable state, no I/O, and no direct memory allocation in this range.
- The data affects iconv conversion results for CNS 11643 plane 2. Incorrect entries would surface as wrong Unicode output for EUC-TW decoding or wrong CNS plane 2 output for EUC-TW encoding.
- Build size and lookup strategy depend on `TABLE_USE_SIZE_OPTIMIZATION`: speed tables trade a larger static footprint for direct indexed lookup, while size tables encode ranges and payloads compactly.
- The chunk-local `from_ucs_speed_cns11643_plane2[]` state is incomplete because the array continues after line 4633.

## Dependencies

- `ccsbi.h` provides generated built-in CCS enablement. It enables the CNS 11643 plane 2 to-UCS table for `_ICONV_FROM_ENCODING_EUC_TW` and the from-UCS table for `_ICONV_TO_ENCODING_EUC_TW`, unless external CCS tables are configured.
- `ccs.h` provides `iconv_ccs_t`, table type constants such as `TABLE_16BIT`, `TABLE_SIZE_OPTIMIZED`, and `TABLE_SPEED_OPTIMIZED`, the `TABLE_USE_SIZE_OPTIMIZATION` selection macro, and sentinel values `INVALC` and `INVBLK`.
- `ccsnames.h` supplies the `ICONV_CCS_CNS11643_PLANE2` string used by the descriptor later in the same file.
- `<_ansi.h>`, `<sys/types.h>`, and `<sys/param.h>` supply Newlib integer typedefs and byte/order-related configuration expected by the shared CCS table code.
- `ccsbi.c` registers `_iconv_ccs_cns11643_plane2` in the built-in CCS table list, but the descriptor itself is below this chunk.
- Neighbor generated tables for `cns11643_plane1.c` and `cns11643_plane14.c` participate in the same EUC-TW encoding family but are separate CCS planes.

## Risks And Invariants

- The primary invariant is exact generated-table fidelity. A single changed numeric literal can silently corrupt character conversion for a specific code point.
- `INVBLK` and `INVALC` both expand to `0xFFFF`, but they have different table-level meanings. Treating them as interchangeable during generation or review would obscure whether a whole block or one character slot is invalid.
- Speed-table heading entries must point to the correct 256-entry block offsets. If a heading value is wrong, an entire high-byte range can resolve through the wrong block.
- Size-table metadata must stay synchronized with the compact payload. The visible header says there are `0x0052` ranges and no unranged codes; consumers depend on those counts and indexes to parse the rest of the array.
- The file is generated and explicitly says not to edit it. Manual edits risk diverging from the generator's source mapping.
- The requested range ends before the final row of from-UCS speed block 98. Any chunk-local parser, syntax check, or array-length check over only lines 1-4633 will report an unterminated initializer even though the full file is complete.
- The later descriptor casts `static const __uint16_t *` tables to `(__uint16_t *)`; consumers must not mutate through those pointers even though the cast drops const qualification.

## Unresolved Cross-Chunk References

- The remaining row of `from_ucs_speed_cns11643_plane2[]` block 98 starts at line 4634, followed by block 99 and the rest of the reverse speed table through line 6683.
- The reverse size-optimized table `from_ucs_size_cns11643_plane2[]` begins later at line 6693 and is not visible in this chunk.
- The public `_iconv_ccs_cns11643_plane2` descriptor is below the table bodies at lines 11915-11945; this chunk cannot show exactly which table pointer is selected in a complete build.
- The generic iconv CCS lookup routines that interpret speed and size table formats are outside this file.
- The generator and original CNS 11643 mapping source are not present in this chunk, so the reason for individual invalid entries, missing blocks, duplicated Unicode/code values, or compact range boundaries must be verified against external generation inputs.


### chunk_fafcfbad0b1a_0002 lines 4634-9834

# Chunk Research: chunk_fafcfbad0b1a_0002

Source path: `sources/newlib-cygwin/newlib/libc/iconv/ccs/cns11643_plane2.c`
Line range: 4634-9834

## Scope

This chunk is a generated iconv CCS table fragment for CNS 11643 plane 2. It contains no functions and no executable statements; its behavior is entirely data-driven through static `__uint16_t` arrays selected by compile-time feature macros and later wired into the file-level `_iconv_ccs_cns11643_plane2` descriptor outside this chunk.

The chunk begins in the middle of `from_ucs_speed_cns11643_plane2[]`, the speed-optimized UCS-to-CNS11643-plane2 table declared before this range. It then closes that table and starts `from_ucs_size_cns11643_plane2[]`, the size-optimized UCS-to-CNS11643-plane2 table. The requested range ends inside the unranged-code portion of the size-optimized table, so the size table is incomplete from this chunk alone.

## APIs And Exports

Visible declarations and data surfaces:

- `from_ucs_speed_cns11643_plane2[]`: a `static const __uint16_t` table active under `ICONV_FROM_UCS_CCS_CNS11643_PLANE2 && !TABLE_USE_SIZE_OPTIMIZATION`. This chunk includes its continuation from line 4634 and its closing brace at line 6681, followed by the closing preprocessor guard at line 6683.
- `from_ucs_size_cns11643_plane2[]`: a `static const __uint16_t` table active under `ICONV_FROM_UCS_CCS_CNS11643_PLANE2 && TABLE_USE_SIZE_OPTIMIZATION`. This chunk includes the declaration at lines 6690-6695, the table header, all range descriptors visible through this chunk, the range payload section, and the start of the unranged `(UCS, CNS)` pairs through line 9834.

There are no public symbols defined in this line range. Both arrays are `static`; file-level export happens later through `_iconv_ccs_cns11643_plane2`, which selects either `from_ucs_speed_cns11643_plane2` or `from_ucs_size_cns11643_plane2` based on `TABLE_USE_SIZE_OPTIMIZATION`.

## Data Layout

### Speed-Optimized UCS-To-CNS Table

Lines 4634-6681 continue the direct-block speed table that starts before this chunk. The table uses a heading block followed by fixed-size blocks addressed by high-byte/index offsets. Within this range the visible block comments run from:

- tail of block 98 immediately before/at line 4634,
- block 99 at array index `0x1500`,
- continuing through block 160 at array index `0x5200`.

Entries are 16-bit CNS code values such as `0x6876`, `0x6F28`, `0x722A`, or the invalid sentinel `INVALC`. The speed table is intended for direct indexed lookup: the converter can use the heading block and per-block offsets to find a UCS code's table slot and read a CNS11643-plane2 code, or reject the input when the slot is `INVALC`.

The speed table closes at line 6681. This chunk therefore owns the final portion of the speed table but depends on the previous chunk for its declaration, heading block, and earlier data blocks.

### Size-Optimized UCS-To-CNS Table

Lines 6690-9834 start and partially populate the size-optimized table. The header at lines 6696-6698 gives the table contract:

- `0x027E`: number of ranges.
- `0x0B48`: number of unranged code values.
- `0x1FAC`: first unranged-code array index.

The size table then contains:

- Range descriptors at lines 6699-7337, where each descriptor is `(first UCS code, last UCS code, payload array index)`.
- Ranges content beginning at line 7338, where each payload block contains CNS values for the corresponding inclusive UCS range, with `INVALC` for holes inside otherwise compact ranges.
- Unranged code pairs beginning at line 9018. Each visible unranged entry is `(UCS code, CNS code)`, for example `0x4E07 -> 0x2126`, and the chunk ends at `0x61BF -> 0x572C` on line 9834.

The size-optimized table is ordered by UCS code in both the range descriptor list and the visible unranged-pair section. It appears designed for lookup code that first checks compact ranges and then searches the unranged pair list.

## Control Flow

There is no local runtime control flow in this chunk. The effective control flow is preprocessor and table-reader driven:

- If `ICONV_FROM_UCS_CCS_CNS11643_PLANE2` is not defined, neither UCS-to-CNS table in this chunk is compiled.
- If `ICONV_FROM_UCS_CCS_CNS11643_PLANE2` is defined without `TABLE_USE_SIZE_OPTIMIZATION`, the speed table fragment in lines 4634-6683 participates in the compiled object.
- If both `ICONV_FROM_UCS_CCS_CNS11643_PLANE2` and `TABLE_USE_SIZE_OPTIMIZATION` are defined, the size table starting at line 6690 participates instead.
- Runtime conversion logic is outside this file/chunk and consumes the selected table through the file-level CCS descriptor.

Within table consumers, invalid input or unmapped Unicode values are represented by `INVALC`, while invalid high-level blocks in the speed table heading are represented by `INVBLK` in the earlier chunk.

## State

The chunk defines immutable static data only:

- No mutable globals.
- No heap allocation.
- No thread-local or process state.
- No side effects.

The only state-like information is structural metadata encoded in table constants, especially the size-table counts and indices at lines 6696-6698. Consumers must interpret these values consistently with the shared CCS lookup implementation.

## Dependencies

Visible dependencies are inherited from the file context:

- `__uint16_t` from included system/newlib headers.
- `INVALC` and `INVBLK` sentinels from the iconv CCS support headers, with `INVALC` heavily used in this chunk.
- Feature macros `ICONV_FROM_UCS_CCS_CNS11643_PLANE2` and `TABLE_USE_SIZE_OPTIMIZATION`.
- The file-level `iconv_ccs_t` descriptor outside this chunk, which points to the selected UCS-to-CNS table.
- External lookup routines in the newlib iconv CCS machinery that understand the speed and size table formats.

The generated comments and numeric values imply the table generator also owns invariants such as range counts, payload indices, and sorted order, but that generator is not visible in this chunk.

## Risks And Edge Cases

- Chunk boundary risk: line 4634 starts inside the speed table. A standalone review of this chunk cannot validate the opening declaration, heading block, or earlier blocks needed for correct direct indexing.
- Truncation risk: line 9834 ends inside the size table's unranged-pair section. This chunk cannot validate the complete count of `0x0B48` unranged values or the closing brace/preprocessor guard.
- Index/count consistency is critical. The size table header advertises `0x027E` ranges, `0x0B48` unranged codes, and first unranged index `0x1FAC`; any changed entry count, inserted value, or removed `INVALC` would shift array indices and silently corrupt conversions.
- Sorted-order assumptions are likely. The range descriptors and unranged pairs are in ascending UCS order in the visible region; binary-search consumers would fail if generation or manual edits broke this property.
- Sentinel correctness matters. `INVALC` entries distinguish unmapped holes from real CNS codes, including within compact ranges. Replacing them with `0x0000` or deleting them would change offsets and lookup results.
- The source states it is generated and should not be manually edited. Manual maintenance has high risk because the arrays encode dense positional contracts rather than self-describing records throughout.

## Unresolved Cross-Chunk References

- Previous chunk `chunk_fe966bf7be2c_0001` is needed for file headers, macro includes, `to_ucs_*` tables, the start of `from_ucs_speed_cns11643_plane2[]`, and its heading block.
- Next chunk `chunk_4fcbe99c976f_0003` is needed for the rest of `from_ucs_size_cns11643_plane2[]`, the close of its preprocessor guard, and the `_iconv_ccs_cns11643_plane2` descriptor that exposes the selected table to iconv.
- The actual lookup algorithms and `iconv_ccs_t` structure are outside this source file, likely in shared newlib iconv CCS support files included via `ccs.h` and `ccsbi.h`.
- The generator that produced the table and could verify counts/order is not visible here.


### chunk_4fcbe99c976f_0003 lines 9835-11948

# Chunk Research: chunk_4fcbe99c976f_0003

Source path: `sources/newlib-cygwin/newlib/libc/iconv/ccs/cns11643_plane2.c`
Line range: 9835-11948

## Scope

This chunk covers the final 2,072 rows of the generated `from_ucs_size_cns11643_plane2[]` table plus the exported built-in CCS descriptor `_iconv_ccs_cns11643_plane2`.

The table portion is inside:

```c
#if defined (ICONV_FROM_UCS_CCS_CNS11643_PLANE2) \
 && (defined (TABLE_USE_SIZE_OPTIMIZATION))
static const __uint16_t from_ucs_size_cns11643_plane2[] = { ... };
#endif
```

The visible mapping rows are all unranged UCS-to-CNS11643 plane 2 pairs annotated with `Array index: 0x1FAC`. They begin at `0x61C1 -> 0x5729` and end at `0x9FA4 -> 0x716F`. The array header and earlier range/unranged entries are outside this chunk; nearby earlier lines show the size-optimized table declares `0x027E` ranges, `0x0B48` unranged codes, and first unranged-code index `0x1FAC`.

## APIs And Exports

The chunk exports one file-visible table tail and one public descriptor:

- `from_ucs_size_cns11643_plane2[]`: `static const __uint16_t` table data used for UCS/Unicode to CNS11643 plane 2 conversion when both `ICONV_FROM_UCS_CCS_CNS11643_PLANE2` and `TABLE_USE_SIZE_OPTIMIZATION` are defined.
- `_iconv_ccs_cns11643_plane2`: `const iconv_ccs_t` descriptor exported to the built-in CCS registry.

The descriptor initializes the generic Newlib iconv CCS table contract:

- `ver = TABLE_VERSION_1`
- `name = ICONV_CCS_CNS11643_PLANE2`
- `bits = TABLE_16BIT`
- `from_ucs_type/from_ucs` selected by `ICONV_FROM_UCS_CCS_CNS11643_PLANE2` and `TABLE_USE_SIZE_OPTIMIZATION`
- `to_ucs_type/to_ucs` selected by `ICONV_TO_UCS_CCS_CNS11643_PLANE2` and `TABLE_USE_SIZE_OPTIMIZATION`

For UCS-to-CNS conversion, the descriptor points to `from_ucs_size_cns11643_plane2` in size-optimized builds, `from_ucs_speed_cns11643_plane2` in speed-optimized builds, or `NULL` when UCS-to-CNS support is not compiled. For CNS-to-UCS conversion, it similarly chooses `to_ucs_size_cns11643_plane2`, `to_ucs_speed_cns11643_plane2`, or `NULL`.

## Control Flow

There is no runtime branching or executable function body in this chunk. Control flow is entirely preprocessor-driven:

- The mapping table tail is compiled only for `ICONV_FROM_UCS_CCS_CNS11643_PLANE2 && TABLE_USE_SIZE_OPTIMIZATION`.
- The descriptor is compiled when either CNS-to-UCS or UCS-to-CNS plane 2 support is enabled by the file-level condition.
- Inside the descriptor initializer, paired `#if/#elif/#else` blocks choose table optimization metadata and table pointers independently for the `from_ucs` and `to_ucs` directions.

Runtime conversion control flow lives in generic iconv table lookup code outside this file. That code will interpret this descriptor's optimization type and table pointer.

## State And Data

The visible table rows are immutable generated data. Each row stores two 16-bit values in sequence: a UCS code point and its CNS11643 plane 2 code. Because all entries in this chunk are part of the unranged section, the lookup algorithm must rely on the table metadata from the earlier array header to know that these are explicit pairs rather than range descriptors or dense range values.

The visible mapping range covers many CJK Unicode code points from the late `0x61xx` area through `0x9FA4`. The CNS11643 plane 2 code values are also 16-bit values, mostly in the graphic-code range such as `0x5729`, `0x6F28`, `0x2126`, and `0x716F`.

The descriptor is also immutable global state. It is referenced by the built-in CCS registry in `ccsbi.c` and declared in `ccsbi.h`. Consumers do not call functions from this chunk; they discover and pass the descriptor through the generic iconv CCS layer.

## Dependencies

This chunk depends on shared iconv CCS definitions outside the requested range:

- `iconv_ccs_t` from `ccs.h`, whose fields match the descriptor initializer order.
- `TABLE_VERSION_1`, `TABLE_16BIT`, `TABLE_SIZE_OPTIMIZED`, and `TABLE_SPEED_OPTIMIZED` from `ccs.h`.
- `ICONV_CCS_CNS11643_PLANE2` from `ccsnames.h`.
- `__uint16_t` from Newlib system headers.
- `TABLE_USE_SIZE_OPTIMIZATION`, which `ccs.h` enables from `PREFER_SIZE_OVER_SPEED` or `__OPTIMIZE_SIZE__`.
- Table symbols defined in other chunks of this same file: `from_ucs_speed_cns11643_plane2`, `from_ucs_size_cns11643_plane2`, `to_ucs_speed_cns11643_plane2`, and `to_ucs_size_cns11643_plane2`.
- Feature macros generated by `ccsbi.h`; for EUC-TW, `_ICONV_FROM_ENCODING_EUC_TW` enables the `to_ucs` side and `_ICONV_TO_ENCODING_EUC_TW` enables the `from_ucs` side.

## Risks And Edge Cases

The generated table is highly sensitive to ordering and count metadata. The chunk starts mid-array, so any manual edit, dropped row, duplicate row, or swapped pair would silently corrupt conversion for a specific code point. The compiler cannot validate that `0x61C1,0x5729`-style pairs match the table header's declared unranged count.

The table pointer casts in the descriptor discard `const` by casting table addresses to `(__uint16_t *)`, even though `iconv_ccs_t` stores `const __uint16_t *`. This is mechanically consistent with the file, but the cast style can hide accidental mutation attempts in less strict call paths.

The `to_ucs_size_cns11643_plane2` descriptor comment says `cns11643_plane2 -> UCS table speed-optimized table` even in the size-optimized branch. This is a generated comment inconsistency; the actual metadata value is `TABLE_SIZE_OPTIMIZED` and the pointer name is the size table.

If only one conversion direction is enabled, the descriptor still supplies metadata for the disabled direction as `TABLE_SPEED_OPTIMIZED` with a `NULL` table pointer. Generic consumers must check the pointer or direction availability rather than trusting the optimization tag alone.

The file-level generation warning says not to edit this file. Fixes should normally be made in the generator or source mapping data, not directly in this generated C file.

## Unresolved Cross-Chunk References

The beginning of `from_ucs_size_cns11643_plane2[]` is outside this chunk. The full layout, range list, dense range data, and earlier unranged pairs must be read from prior chunks to verify the `0x027E`, `0x0B48`, and `0x1FAC` metadata against the actual array contents.

The speed-optimized UCS-to-CNS table and both CNS-to-UCS tables are outside this chunk. The descriptor references them conditionally, so a whole-file report must merge those definitions to describe all possible build configurations.

The generic lookup algorithms that interpret `TABLE_SIZE_OPTIMIZED` and the size-table format are outside this source file. This chunk exposes the data and descriptor only, not the binary-search or range lookup behavior.

The built-in registry and CES-level use are outside the chunk. Nearby project references show `_iconv_ccs_cns11643_plane2` is registered in `ccsbi.c`, declared in `ccsbi.h`, and associated with EUC-TW plane prefix `"\x8e\xa2"` in `ces/euc.c`.

