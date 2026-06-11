# Research: sources/pkg-config/glib/glib/glib-mirroring-tab/gen-mirroring-tab.c

Source group: `group-007615-5260e84d2611`
Grouped report: `Docs/researches/groups/group-007615-5260e84d2611_research.md`

## `sources/pkg-config/glib/glib/glib-mirroring-tab/gen-mirroring-tab.c`
- Purpose: Offline generator that reads Unicode `BidiMirroring.txt` and emits compressed C data/macros for GLib mirroring lookup.
- Important symbols: fixed `UNICODE_CHARS` table of signed deltas, `max_dist`, `read_bidi_mirroring_txt()`, `gen_mirroring_tab()`, and emitted macro `GLIB_GET_MIRRORING(x)`.
- Dependencies/config: Uses GLib basic types (`gunichar`, `gint8/16/32`) and the local `pack_table()` compressor. Input file type is hardcoded to `BidiMirroring.txt`.
- Integration role: Produces a generated header consumed elsewhere for fast Unicode mirrored-character mapping.
- Risks: Statically allocates a 0x110000-entry signed-int table, so generator memory footprint is large. Input parsing is strict and aborts on malformed pairs. Command-line interface is minimal and exits on first error.
- Study notes: It stores per-codepoint delta (`mirror - codepoint`), then picks the smallest signed integer width that can represent the max absolute delta before handing the table to `pack_table()`.
