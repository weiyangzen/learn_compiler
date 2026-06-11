# Research: sources/pkg-config/glib/glib/gscripttable.h

Source group: `group-007620-5264c259f0b4`
Grouped report: `Docs/researches/groups/group-007620-5264c259f0b4_research.md`

## `sources/pkg-config/glib/glib/gscripttable.h`

Generated GLib Unicode-script data table. The header says it was produced by `gen-script-table.pl` from `Scripts-6.2.0.txt` on 2012-08-31, so it is data, not handwritten logic. Its purpose is to map Unicode code points to `G_UNICODE_SCRIPT_*` values.

- Important symbols:
  - `G_EASY_SCRIPTS_RANGE 8192`: defines a fast-path coverage window.
  - `g_script_easy_table[8192]`: dense `guchar` lookup table for code points `0x0000` through `0x1FFF`; entries are script enum constants such as `G_UNICODE_SCRIPT_LATIN`, `...COMMON`, `...INHERITED`, `...UNKNOWN`.
  - `g_script_table[]`: compact range table for code points starting at `0x2000`; each row is `{ gunichar start, guint16 chars, guint16 script }`, i.e. a start code point, run length/count, and script id.

- Dependencies and format assumptions:
  - Depends on GLib scalar types `guchar`, `gunichar`, `guint16`.
  - Depends on the full `G_UNICODE_SCRIPT_*` enum/macro set being defined elsewhere.
  - The split between dense low-range data and run-length-like higher-range data suggests a lookup routine elsewhere that branches on `< G_EASY_SCRIPTS_RANGE` and otherwise scans/binary-searches `g_script_table`.

- Integration role:
  - This is binary-relevant static data embedded into GLib’s Unicode support.
  - The table covers many scripts and compatibility/presentation blocks, including BMP and supplementary planes (`0x10000+`), so it is foundational for any API that reports a character’s Unicode script.

- Risks:
  - The dataset is tied to Unicode `6.2.0`; newer scripts and later reclassifications will be absent unless regenerated.
  - Because it is generated, manual edits would be fragile and likely overwritten.
  - `g_script_table` uses `guint16 chars`; large continuous regions must be split into multiple records, so generator correctness matters.

- Study notes:
  - Low code points are intentionally optimized as a flat array; higher planes use ranges to keep size manageable.
  - `COMMON`, `INHERITED`, and `UNKNOWN` occur frequently, so callers likely need to handle “not language-specific” separately from script-specific matches.
  - The manifest only shows data, not the consuming lookup function, so behavior such as exact search algorithm or fallback semantics is not visible here.
