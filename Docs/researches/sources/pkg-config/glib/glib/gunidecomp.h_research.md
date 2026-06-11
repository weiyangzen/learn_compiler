# Research: sources/pkg-config/glib/glib/gunidecomp.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/pkg-config/glib/glib/gunidecomp.h`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/pkg-config/glib/glib/gunidecomp.h/chunk-bf71b0f3075e-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/pkg-config/glib/glib/gunidecomp.h/chunk-bf71b0f3075e-00002-of-00003_research.md` |
| 3 | 524288-591157 | `Docs/researches/chunks/sources/pkg-config/glib/glib/gunidecomp.h/chunk-bf71b0f3075e-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-bf71b0f3075e-00001-of-00003`

## `sources/pkg-config/glib/glib/gunidecomp.h`

This generated header provides Unicode normalization lookup data for GLib. The visible chunk defines constants, compact page-indexed canonical combining class tables, and the beginning of a decomposition lookup table used to map Unicode code points to canonical and compatibility decomposition sequences.

Important symbols and configuration:
- Include guard is `DECOMP_H`; the file says it is automatically generated and should not be edited manually.
- `G_UNICODE_LAST_CHAR` is `0x10ffff`, matching the Unicode scalar range ceiling.
- `G_UNICODE_MAX_TABLE_INDEX` is `(0x110000 / 256)`, used as a sentinel-style offset for page-table entries that have no data.
- `G_UNICODE_LAST_CHAR_PART1` is `0x2FAFF`; `G_UNICODE_LAST_PAGE_PART1` is `762`, splitting the Unicode space into table parts.
- `G_UNICODE_NOT_PRESENT_OFFSET` is `65535`, used in decomposition entries where canonical or compatibility decomposition is absent.
- `cclass_data[][256]` stores combining class values by sparse Unicode page. Visible pages include low combining-mark pages such as 3-32, selected later pages such as 166-278, and pages 465-466.
- `combining_class_table_part1[763]` maps Unicode page numbers up to page 762 to either an index into `cclass_data` or the sentinel `G_UNICODE_MAX_TABLE_INDEX`.
- `combining_class_table_part2[768]` begins a second page-index table; in this visible chunk it is mostly sentinel values.
- `typedef struct decomposition { gunichar ch; guint16 canon_offset; guint16 compat_offset; }` defines decomposition index records.
- `decomp_table[]` is sorted by Unicode code point in the visible region. Each row maps `ch` to offsets into an unavailable decomposition-sequence pool, with `G_UNICODE_NOT_PRESENT_OFFSET` marking missing canonical or compatibility data.

Dependencies:
- Requires GLib integer and Unicode typedefs: `guchar`, `gint16`, `gunichar`, and `guint16`.
- Depends on other generated normalization data not visible in this chunk, especially the decomposition sequence storage referenced by offsets such as `49`, `5165`, `14573`, etc.
- The data is tied to a particular Unicode database generation; the chunk itself does not expose the generator or Unicode version.

Integration role:
- This is not algorithmic code but ABI-relevant static data compiled into GLib Unicode normalization support.
- Consumers likely perform page-based lookup: compute page/code-point low byte, resolve the page through `combining_class_table_part1` or part 2, then index `cclass_data`.
- Decomposition lookup likely uses `decomp_table` with binary search or generated range lookup, then chooses `canon_offset` or `compat_offset` depending on normalization form.

Risks:
- Manual edits would easily corrupt Unicode normalization behavior; offsets and table indices must stay synchronized with the generated decomposition string pool.
- `gint16` table entries intentionally store sentinel-like values derived from `G_UNICODE_MAX_TABLE_INDEX`; code using them must distinguish table indexes from missing-page markers correctly.
- `guint16` offsets cap representable decomposition data at `65535`; `65535` is reserved as “not present,” so generator output must avoid valid offsets colliding with that sentinel.
- The visible chunk is partial and ends mid-entry around `0xfe6...`, so completeness, final array sizes, and closing declarations cannot be verified from this prompt.

Study notes:
- Treat numeric combining classes such as `230`, `220`, `216`, `1`, `7`, and `9` as Unicode Canonical Combining Class values, not arbitrary flags.
- Compatibility-only entries include many formatting, superscript/subscript, circled, CJK compatibility, Arabic presentation, and unit-symbol code points.
- Canonical entries dominate Latin accented letters, Greek, Cyrillic, Indic, Tibetan, Japanese voiced kana, and CJK compatibility ideographs.
- Repeated offsets indicate shared decomposition sequences; changing one sequence pool entry would affect multiple code points.

### Chunk 2: `chunk-bf71b0f3075e-00002-of-00003`

## `sources/pkg-config/glib/glib/gunidecomp.h`

This chunk is a generated Unicode decomposition data header used by GLib-style Unicode normalization code. It is a partial view: it starts mid-table, includes the full visible `decomp_expansion_string`, defines `decomposition_step`, and begins `decomp_step_table`.

Important visible symbols and data:

- `G_UNICODE_NOT_PRESENT_OFFSET` is used as a sentinel in decomposition table rows where one of two offset fields is absent.
- The leading visible table rows map Unicode scalar values to offsets in `decomp_expansion_string`; examples cover Arabic presentation forms, fullwidth ASCII/kana, mathematical alphanumeric symbols, Arabic mathematical alphabetic symbols, enclosed/circled forms, Japanese compatibility forms, and CJK compatibility ideographs.
- `static const gchar decomp_expansion_string[]` is a large NUL-separated UTF-8 string pool. Comments annotate byte offsets, and table rows point into this pool.
- `typedef struct { gunichar ch; gunichar a; gunichar b; } decomposition_step;` defines a compact binary decomposition record.
- `static const decomposition_step decomp_step_table[]` begins with canonical-looking two-codepoint decompositions such as `À -> A + U+0300`, `Á -> A + U+0301`, etc.

Dependencies are GLib Unicode scalar/string types: `gchar` and `gunichar`. The file also depends on the sentinel macro and likely on surrounding lookup code not visible in this chunk. The data itself is static const, so including this header in multiple C translation units could duplicate large read-only tables unless the surrounding project only includes it from one implementation file.

Integration role: this is not business logic; it is a generated lookup substrate for Unicode decomposition/normalization. The offset table and string blob work together: numeric offsets must exactly match byte positions in `decomp_expansion_string`. The `decomp_step_table` provides direct binary decomposition triples for code points that decompose into two Unicode scalars.

Risks and maintenance notes:

- Manual edits are high risk because every offset comment/table value must stay byte-accurate.
- The string pool stores UTF-8 bytes, not `gunichar` arrays; consumers must treat offsets as byte offsets into NUL-terminated UTF-8 substrings.
- Some decompositions expand to compatibility text like ASCII punctuation, units, fractions, kana sequences, Hangul jamo, Arabic ligatures, and CJK ideographs, so callers need to distinguish decomposition modes using the table fields/sentinel logic.
- The chunk ends mid-entry in `decomp_step_table`, so table length, sorting guarantees, lookup functions, and generation provenance are not visible here.

### Chunk 3: `chunk-bf71b0f3075e-00003-of-00003`

## `sources/pkg-config/glib/glib/gunidecomp.h`

This chunk is the tail of a large static Unicode decomposition table. Each visible row has three hexadecimal Unicode scalar values shaped like `{ source, first, second }`; `second == 0x00000` appears to mean a one-codepoint decomposition, while nonzero `second` means a two-codepoint decomposition.

Important visible content includes decomposition mappings for Latin accented letters, Greek, Cyrillic, Arabic, Indic scripts, Tibetan, Japanese kana with voiced/semi-voiced marks, Hebrew presentation forms, musical symbols, CJK compatibility ideographs, and supplementary-plane compatibility ideographs. Entries are ordered by source code point in the visible region, which likely matters for lookup code such as binary search, though the lookup implementation is not present in this chunk.

There are no functions, includes, or type declarations visible here. The only visible preprocessor structure is the closing guard:

```c
#endif /* DECOMP_H */
```

Dependencies are implicit: the consumer must define the containing array/type before this chunk and interpret the integer fields as Unicode code points. Some decompositions are recursive by data shape, for example rows can decompose to another precomposed code point plus a combining mark, so normalization code must keep expanding until it reaches base characters and combining marks.

Integration role is data-only ABI/support infrastructure for Unicode normalization or decomposition inside GLib. Because it is a generated-looking header table, hand edits are risky: ordering, Unicode version consistency, singleton-versus-pair semantics, and supplementary-plane values above `0xffff` all need preservation. Study this as Unicode database material rather than algorithmic code; the interesting behavior comes from the consumer lookup and normalization routines outside the provided chunk.
