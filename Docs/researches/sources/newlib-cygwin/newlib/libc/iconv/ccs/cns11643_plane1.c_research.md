# Research: sources/newlib-cygwin/newlib/libc/iconv/ccs/cns11643_plane1.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_19c7338441ed_0001: lines 1-4630
- chunk_8f27996c64e0_0002: lines 4631-10122
- chunk_43d5c5a9b130_0003: lines 10123-11211

## Synthesized Findings

### chunk_19c7338441ed_0001 lines 1-4630

# Chunk Research: chunk_19c7338441ed_0001

Source path: `sources/newlib-cygwin/newlib/libc/iconv/ccs/cns11643_plane1.c`  
Line range: 1-4630

## Scope

This chunk is the first part of an automatically generated Newlib iconv CCS table source for `cns11643_plane1`. It contains:

- The file prologue and build guards for enabling this CCS only when `ICONV_TO_UCS_CCS_CNS11643_PLANE1` or `ICONV_FROM_UCS_CCS_CNS11643_PLANE1` is defined.
- The complete `to_ucs_speed_cns11643_plane1[]` table for CNS11643 plane 1 code to UCS lookup, lines 18-2207.
- The complete `to_ucs_size_cns11643_plane1[]` table for the same direction in compact range form, lines 2209-3111.
- The beginning of `from_ucs_speed_cns11643_plane1[]`, lines 3113-4630, covering the heading block and data blocks through `Block 110, Array index 0x2D00`; the array continues in a later chunk.

## APIs And Data Exposed

The chunk defines three file-local `static const __uint16_t` arrays when their preprocessor conditions are true:

- `to_ucs_speed_cns11643_plane1[]`: enabled by `ICONV_TO_UCS_CCS_CNS11643_PLANE1` and no `TABLE_USE_SIZE_OPTIMIZATION`. It is a speed-optimized 16-bit lookup table declared as 33792 bytes.
- `to_ucs_size_cns11643_plane1[]`: enabled by `ICONV_TO_UCS_CCS_CNS11643_PLANE1` and `TABLE_USE_SIZE_OPTIMIZATION`. It is a size-optimized 16-bit lookup table declared as 12138 bytes.
- `from_ucs_speed_cns11643_plane1[]`: enabled by `ICONV_FROM_UCS_CCS_CNS11643_PLANE1` and no `TABLE_USE_SIZE_OPTIMIZATION`. This chunk only includes the first part of the 50176-byte array.

No callable functions are defined in this range. The public descriptor `_iconv_ccs_cns11643_plane1` is not in this chunk; later lines bind one of these arrays into `iconv_ccs_t`.

## Control Flow

All control flow in this range is compile-time selection:

- The whole file body is excluded unless at least one CNS11643 plane 1 conversion direction is enabled.
- `ccsbi.h` defines the plane 1 macros from EUC-TW build macros: `_ICONV_FROM_ENCODING_EUC_TW` enables the `TO_UCS` table, and `_ICONV_TO_ENCODING_EUC_TW` enables the `FROM_UCS` table.
- `ccs.h` defines `TABLE_USE_SIZE_OPTIMIZATION` when `PREFER_SIZE_OVER_SPEED` or `__OPTIMIZE_SIZE__` is set, selecting the compact tables instead of the speed tables.

Runtime lookup is handled outside this file by the generic table CES implementation. For speed tables, `find_code_speed()` uses the high byte of a 16-bit input as an index into the heading block, treats `INVBLK` as a missing high-byte block, and otherwise adds the low byte to the returned block offset. For size tables, `find_code_size()` binary-searches the range list and indexes into the range payload.

## Table Layout And State

The speed table layout in this chunk is state encoded as constants:

- The first 256 entries are the heading block.
- Each heading entry is either `INVBLK` or an offset such as `0x0100`, `0x0200`, etc.
- Each referenced block is 256 entries and contains either a mapped 16-bit value or `INVALC`.
- `to_ucs_speed_cns11643_plane1[]` maps CNS11643 plane 1 byte pairs to UCS code points. Its populated high-byte blocks are annotated as CNS blocks 34-39 and 67-126.
- `from_ucs_speed_cns11643_plane1[]` maps UCS code points to CNS11643 plane 1 byte pairs. Within this chunk, it starts at UCS high-byte heading coverage and reaches block 110 at offset `0x2D00`; later blocks are outside this line range.

The size table layout is also fully contained in this chunk:

- Header values are `0x0042` ranges, `0x0000` unranged codes, and first unranged-code index `0x17B5`.
- The range list begins at array index `0x0003`.
- The table declares ranges from `0x2121-0x2139`, `0x213E-0x217E`, and then dense CNS code ranges through `0x7D21-0x7D4B`.
- The final comment says `Unranged codes (66 codes)`, but the header says zero unranged codes. This appears to be a generator/comment inconsistency visible in the chunk; consumers follow the numeric header, not the comment.

There is no mutable state in this chunk. All arrays are `static const`, so runtime state is limited to external descriptors and converter instances that hold pointers to these tables.

## Dependencies

Direct includes in this chunk:

- `ccsbi.h`: generated enablement and forward declarations for built-in CCS tables.
- `_ansi.h`, `sys/types.h`, `sys/param.h`: Newlib/platform typedef and byte-order support.
- `ccs.h`: defines `iconv_ccs_t`, `TABLE_16BIT`, optimization constants, and marker values `INVALC`/`INVBLK`.
- `ccsnames.h`: provides `ICONV_CCS_CNS11643_PLANE1`, used later in the descriptor outside this chunk.

Important external consumers and integrations:

- `sources/newlib-cygwin/newlib/libc/iconv/ces/table.c` performs table lookup using the layouts defined here.
- `sources/newlib-cygwin/newlib/libc/iconv/ccs/ccsbi.c` registers `_iconv_ccs_cns11643_plane1` in `_iconv_ccs[]` when enabled.
- `sources/newlib-cygwin/newlib/libc/iconv/ces/euc.c` names `cns11643_plane1` as EUC-TW plane 1 with no prefix, two bytes, and MSB handling enabled.
- `cns11643_plane2.c` and `cns11643_plane14.c` are sibling plane tables used by EUC-TW but are not defined here.

## Risks And Edge Cases

- Generated data must stay aligned with the generic table ABI. A single missing, inserted, or shifted `__uint16_t` value can corrupt all later lookups because offsets are positional.
- `INVALC` and `INVBLK` are both `0xFFFF`; correctness depends on lookup context distinguishing invalid blocks from invalid code entries.
- The speed table heading and block offsets assume 256-entry blocks. Any consumer that changes `find_code_speed()` semantics would break these generated tables.
- The size table has a suspicious `Unranged codes (66 codes)` comment despite a zero unranged-count header. This is probably harmless for current code because the header controls lookup, but it is a useful regeneration-check signal.
- Only 16-bit UCS values are representable through these tables. The generic converter rejects `from UCS` inputs above `0xFFFF`.
- The chunk ends in the middle of `from_ucs_speed_cns11643_plane1[]`; line 4630 is not a standalone compilation unit boundary.
- The file header says it is generated and should not be hand-edited. Behavioral fixes should target the generator/source mapping data rather than patching individual literals.

## Unresolved Cross-Chunk References

- The remainder and closing brace of `from_ucs_speed_cns11643_plane1[]` are in later chunks.
- The complete `from_ucs_size_cns11643_plane1[]` table is in later chunks.
- The public `_iconv_ccs_cns11643_plane1` descriptor that publishes the selected table pointers is in later chunks.
- End-of-file preprocessor closure for the top-level CNS11643 plane 1 guard is outside this chunk.
- Any whole-file assessment of bidirectional mapping consistency requires comparing this chunk's complete `to_ucs_*` tables with the later complete `from_ucs_*` tables.


### chunk_8f27996c64e0_0002 lines 4631-10122

# Chunk Research: chunk_8f27996c64e0_0002

Source path: `sources/newlib-cygwin/newlib/libc/iconv/ccs/cns11643_plane1.c`
Line range: 4631-10122

## Scope

This chunk is generated Newlib iconv CCS mapping data for `cns11643_plane1`. It contains no callable functions and no hand-written conversion logic. The visible data is part of the UCS-to-CNS direction only, split across the compile-time speed-optimized and size-optimized table variants.

The first portion, lines 4631-6358, is inside `from_ucs_speed_cns11643_plane1[]`, the speed-optimized `static const __uint16_t` table selected when `ICONV_FROM_UCS_CCS_CNS11643_PLANE1` is defined and `TABLE_USE_SIZE_OPTIMIZATION` is not defined. The requested range starts mid-table in the preceding block and continues through blocks 111-160 plus blocks 255-256, then closes the array and its conditional.

The second portion, lines 6367-10122, begins `from_ucs_size_cns11643_plane1[]`, the size-optimized `static const __uint16_t` table selected when both `ICONV_FROM_UCS_CCS_CNS11643_PLANE1` and `TABLE_USE_SIZE_OPTIMIZATION` are defined. It includes the size-table header, the full range directory, range payload values, and the beginning through midsection of the unranged two-word mapping list.

## APIs And Exports

This chunk defines internal table storage, not public C APIs:

- `from_ucs_speed_cns11643_plane1[]`: a dense two-level lookup table for UCS-to-CNS conversion.
- `from_ucs_size_cns11643_plane1[]`: a compact lookup table encoding sorted UCS ranges plus explicit unranged UCS/code pairs.

Both arrays are `static const __uint16_t`, so they are file-local data objects. They become externally reachable only through the file-level `_iconv_ccs_cns11643_plane1` descriptor outside this chunk, which conditionally stores a `(__uint16_t *)` pointer to one of these arrays.

The values in the arrays are CNS 11643 plane 1 codes such as `0x6047`, `0x6D49`, `0x2266`, and `0x615D`, Unicode scalar values used as keys in comments or pair records, and sentinel constants `INVBLK` and `INVALC` for invalid blocks or invalid code points. The sentinel definitions and lookup interpretation are supplied by the surrounding iconv CCS support headers and runtime.

## Control Flow

There is no executable branch or loop in this chunk. The control flow is data-driven and belongs to the generic iconv CCS lookup code:

- In speed mode, the converter uses a UCS input code to select a high-byte block from the heading block and then index a 256-entry block. `INVBLK` means the high-byte block is absent. `INVALC` means the selected low-byte slot does not map to CNS plane 1.
- In size mode, the converter reads the first three words as metadata: `0x017D` ranges, `0x0DA3` unranged codes, and first unranged-code index `0x0FCB`. It then searches the range directory, indexes into the range payload area, and falls back to the unranged `(UCS, CNS)` pair list for sparse mappings.
- The range-directory entries have the form `(first UCS, last UCS, payload array index)`. For example, visible range entries include `0x02C7-0x02CB -> 0x047A`, `0x610D-0x610F -> 0x089D`, and many CJK ranges up through the later range payloads.
- The unranged list entries have the form `(UCS code, CNS code)` and are marked with comments such as `/* Array index: 0x0FCB */`. In this chunk the visible unranged pairs begin at `0x00A7 -> 0x2170` and continue through `0x8431 -> 0x6630` before the requested range ends.

## State And Data Layout

The speed table portion begins in the tail of block 110 and then covers block comments:

- `Block 111, Array index 0x2E00` through `Block 160, Array index 0x5F00`.
- `Block 255, Array index 0x6000`.
- `Block 256, Array index 0x6100`.

Each speed block is a 256-entry table segment. Entries are CNS codes where a UCS code maps, or `INVALC` for holes. The block comments identify the UCS high-byte block being represented. For instance, `Block 111` covers UCS values in the `0x6Fxx` neighborhood, while later blocks cover progressively higher UCS planes/blocks represented by the generated table. The final visible speed block has compatibility/fullwidth mappings such as `0xFFE0 -> 0x2266`, `0xFFE1 -> 0x2267`, and `0xFFE5 -> 0x2264` encoded by their low-byte positions in block 256.

The size table starts with a compact metadata header:

- `0x017D` range records.
- `0x0DA3` unranged code records.
- `0x0FCB` as the first array index for unranged records.

The range directory occupies the beginning of `from_ucs_size_cns11643_plane1[]`, with one three-word record per range. The requested chunk includes the complete directory and the corresponding payload runs for many ranges. Range payloads are dense CNS-code sequences keyed by consecutive UCS values and can include `INVALC` holes for unmapped UCS values inside a broader range.

The unranged section begins at line 7678 and is a sorted list of sparse two-word pairs. It first covers punctuation, mathematical symbols, drawing glyphs, geometric symbols, units, and common CJK ideographs, then continues into radicals and CJK blocks. The requested range stops mid-unranged-list at `0x8431 -> 0x6630`; later pairs continue after this chunk.

## Dependencies

This data depends on surrounding declarations and generic iconv infrastructure outside the requested range:

- `__uint16_t` comes from included system/Newlib headers earlier in the file.
- `INVBLK` and `INVALC` come from the CCS table support headers, likely `ccsbi.h` or related included headers.
- Compile-time selectors `ICONV_FROM_UCS_CCS_CNS11643_PLANE1` and `TABLE_USE_SIZE_OPTIMIZATION` decide whether either table in this chunk is compiled.
- The file-level `_iconv_ccs_cns11643_plane1` descriptor after this chunk chooses the active table pointer and declares the table as `TABLE_SPEED_OPTIMIZED` or `TABLE_SIZE_OPTIMIZED`.
- Runtime lookup semantics are supplied by shared iconv CCS code, not by this generated table file.

## Risks And Edge Cases

The main risk is table-shape corruption. The generic lookup code likely trusts the metadata counts, array indexes, and block offsets; a single wrong word can misalign large parts of the conversion table while still compiling cleanly.

The speed table is sparse and relies on `INVBLK`/`INVALC` being interpreted differently. Confusing an absent high-byte block with an invalid low-byte slot would change fallback behavior for unmapped UCS values.

The size table has several internal invariants: range records must remain sorted and non-overlapping, range payload indexes must point to the correct payload starts, `0x0FCB` must match the first unranged record index, and the `0x0DA3` unranged count must match the full pair list beyond this chunk. These invariants are not enforced by the C compiler.

Because this is generated data, manual edits are risky. The file header says it was generated automatically, and the two table variants must stay semantically equivalent even though their layouts differ.

## Unresolved Cross-Chunk References

The requested range starts mid-`from_ucs_speed_cns11643_plane1[]`; the heading block, earlier blocks, array declaration, and opening conditional are in the previous chunk.

The requested range ends mid-`from_ucs_size_cns11643_plane1[]` unranged pair list. The remaining unranged mappings, the close of the size table, and the final `_iconv_ccs_cns11643_plane1` descriptor are in a later chunk.

The inverse CNS-to-UCS tables (`to_ucs_speed_cns11643_plane1[]` and `to_ucs_size_cns11643_plane1[]`) are outside this range. A whole-file report should compare those inverse tables with the UCS-to-CNS mappings here to identify duplicate Unicode mappings or one-way aliases.

The exact algorithms that consume speed and size tables are outside this file slice, so details such as binary-search strategy, error return behavior, and how `INVALC` propagates to iconv callers must be resolved from the shared CCS lookup implementation.


### chunk_43d5c5a9b130_0003 lines 10123-11211

# Chunk Research: chunk_43d5c5a9b130_0003

Source path: `sources/newlib-cygwin/newlib/libc/iconv/ccs/cns11643_plane1.c`
Line range: 10123-11211

## Scope

This chunk covers the tail of the generated CNS 11643 plane 1 built-in CCS table source. Lines 10123-11170 are data entries and closure for the size-optimized UCS-to-CNS11643-plane1 table. Lines 11174-11208 define the exported built-in CCS descriptor `_iconv_ccs_cns11643_plane1`. Line 11210 closes the outer compile guard for this generated file.

## APIs and Exports

- Exports `const iconv_ccs_t _iconv_ccs_cns11643_plane1` at lines 11178-11208 when either `ICONV_TO_UCS_CCS_CNS11643_PLANE1` or `ICONV_FROM_UCS_CCS_CNS11643_PLANE1` enabled the file body.
- The descriptor uses the `iconv_ccs_t` structure declared in `ccs.h`, with fields for table version, CCS name, bit width, UCS-to-CCS optimization type/table pointer, and CCS-to-UCS optimization type/table pointer.
- The descriptor declares:
  - `TABLE_VERSION_1` at line 11181.
  - `ICONV_CCS_CNS11643_PLANE1` at line 11182.
  - `TABLE_16BIT` at line 11183.
- The descriptor conditionally points `from_ucs` to either `from_ucs_size_cns11643_plane1`, `from_ucs_speed_cns11643_plane1`, or `NULL` depending on `ICONV_FROM_UCS_CCS_CNS11643_PLANE1` and `TABLE_USE_SIZE_OPTIMIZATION` at lines 11184-11195.
- It conditionally points `to_ucs` to either `to_ucs_size_cns11643_plane1`, `to_ucs_speed_cns11643_plane1`, or `NULL` depending on `ICONV_TO_UCS_CCS_CNS11643_PLANE1` and `TABLE_USE_SIZE_OPTIMIZATION` at lines 11196-11207.

## Data Layout

- Lines 10123-11169 are pairs of 16-bit literals in the `from_ucs_size_cns11643_plane1[]` initializer that began before this chunk.
- Earlier visible context shows this size-optimized table begins at lines 6370-6375 with:
  - ranges count `0x017D`
  - unranged code count `0x0DA3`
  - first unranged pair index `0x0FCB`
- In this chunk, every mapping comment says `Array index: 0x0FCB`; this is the unranged mapping section, where each logical record is a pair:
  - first value: UCS code point, e.g. `0x83CC`, `0xFFE0`
  - second value: CNS11643 plane 1 code, e.g. `0x6165`, `0x2266`
- The visible mappings run from CJK and symbol-adjacent Unicode values beginning at `0x83CC` on line 10123 through fullwidth currency symbols `0xFFE0`, `0xFFE1`, and `0xFFE5` on lines 11167-11169.
- The table terminates with `};` at line 11170 and is compiled only inside `ICONV_FROM_UCS_CCS_CNS11643_PLANE1 && TABLE_USE_SIZE_OPTIMIZATION`, closed at line 11172.

## Control Flow

- There is no runtime branching or executable function body in this chunk.
- Compile-time control flow selects table availability and descriptor pointer fields:
  - If `ICONV_FROM_UCS_CCS_CNS11643_PLANE1` and `TABLE_USE_SIZE_OPTIMIZATION` are set, the descriptor advertises `TABLE_SIZE_OPTIMIZED` and points to `from_ucs_size_cns11643_plane1`.
  - If `ICONV_FROM_UCS_CCS_CNS11643_PLANE1` is set without `TABLE_USE_SIZE_OPTIMIZATION`, it advertises `TABLE_SPEED_OPTIMIZED` and points to `from_ucs_speed_cns11643_plane1`.
  - If UCS-to-CNS conversion is not built, it still records `TABLE_SPEED_OPTIMIZED` but stores a `NULL` `from_ucs` pointer.
  - The same pattern is repeated for CNS-to-UCS selection using `ICONV_TO_UCS_CCS_CNS11643_PLANE1`.
- Runtime consumers in the table CES code choose lookup helpers from the descriptor optimization field: size-optimized tables are passed to `find_code_size`, while speed-optimized tables are passed to `find_code_speed`.

## State and Mutability

- All state in this chunk is static or const data. The mapping array is `static const __uint16_t` in its declaration before the chunk, and `_iconv_ccs_cns11643_plane1` is a global const descriptor.
- The chunk introduces no mutable globals, heap allocation, file IO, or side effects.
- The descriptor stores pointers cast to `(__uint16_t *)`, dropping const at the cast site even though the underlying arrays are declared const. Consumers should treat these tables as read-only.

## Dependencies

- Depends on macros and typedefs from included headers visible near the top of the file: `ccsbi.h`, `_ansi.h`, `sys/types.h`, `sys/param.h`, `ccs.h`, and `ccsnames.h`.
- Depends on generated arrays declared in other chunks of the same file:
  - `to_ucs_speed_cns11643_plane1`
  - `to_ucs_size_cns11643_plane1`
  - `from_ucs_speed_cns11643_plane1`
  - `from_ucs_size_cns11643_plane1`
- Depends on build feature macros:
  - `ICONV_TO_UCS_CCS_CNS11643_PLANE1`
  - `ICONV_FROM_UCS_CCS_CNS11643_PLANE1`
  - `TABLE_USE_SIZE_OPTIMIZATION`
- The exported descriptor is expected to be referenced from the built-in CCS registry declared in `ccsbi.h` and used by iconv CES table conversion code.

## Risks and Edge Cases

- Generated-data integrity is the main risk. Any incorrect literal pair in lines 10123-11169 silently changes conversion results for affected UCS code points.
- The size-optimized table header, range section, and first-unranged index live outside this chunk. This chunk assumes the repeated `0x0FCB` comments match the actual `FIRST_UNRANGED_INDEX_INDEX` metadata and that the total unranged pair count remains consistent.
- Because the descriptor can expose a `NULL` table pointer when a conversion direction is disabled, callers must honor build-time direction support and avoid using absent tables.
- The descriptor fallback optimization type for missing directions is `TABLE_SPEED_OPTIMIZED` even with a `NULL` pointer. This appears to match nearby generated CCS files, but it means the pointer is the authoritative absence signal.
- The comments on lines 11199 and 11203 both say "speed-optimized table" for CNS-to-UCS, even line 11199 selects `to_ucs_size_cns11643_plane1`; this is a documentation/comment inconsistency, not a functional difference.
- The cast from `const __uint16_t *` table storage to `__uint16_t *` may be tolerated by the existing `iconv_ccs_t` field type but weakens compile-time const protection.

## Unresolved Cross-Chunk References

- The start of `from_ucs_size_cns11643_plane1[]`, including metadata and the range list, is before this chunk and must be validated with prior chunks for full table consistency.
- The speed-optimized UCS-to-CNS table and both CNS-to-UCS tables are outside this chunk; this chunk only selects them by symbol name in the descriptor.
- The outer file guard opened before this range controls whether `_iconv_ccs_cns11643_plane1` is emitted at all; only its closing `#endif` is visible here.
- Lookup semantics for the size-optimized pair stream depend on `find_code_size` in the CES table implementation, outside this source file.

