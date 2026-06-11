# Research: sources/pkg-config/glib/glib/glib-mirroring-tab/packtab.c

Source group: `group-007615-5260e84d2611`
Grouped report: `Docs/researches/groups/group-007615-5260e84d2611_research.md`

## `sources/pkg-config/glib/glib/glib-mirroring-tab/packtab.c`
- Purpose: Generic table compressor that converts a dense integer table into a multilevel packed lookup structure plus C macros/arrays.
- Important symbols: `pack_table()` public entry; recursive search in `bt()`/`solve()`; emission in `write_array()`/`write_source()`/`write_out()`. Global state tracks partition sizes, best shape, and output metadata.
- Dependencies/config: Pure C stdlib/stdio/string; depends on `packtab.h`. Supports tables up to `2^21` elements per the file comment and uses large static work buffers (`uni_table`).
- Integration role: Shared generator backend used here to reduce generated Unicode tables into compact static arrays with bounded lookup depth.
- Risks: Heavy global mutable state makes it non-reentrant and unsuitable as a library in concurrent contexts. Search complexity can grow quickly with `max_depth`. Fixed-size static arrays and assumptions around `N <= 2^21` are hard limits.
- Study notes: Compression works by clustering equal table slices, recursively deduplicating them, then emitting nested arrays and a macro that walks bit partitions of the key.
