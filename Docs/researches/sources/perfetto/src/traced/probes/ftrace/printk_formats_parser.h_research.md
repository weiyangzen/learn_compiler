# Research: sources/perfetto/src/traced/probes/ftrace/printk_formats_parser.h

Source group: `group-007550-cc9e68ace9a1`
Grouped report: `Docs/researches/groups/group-007550-cc9e68ace9a1_research.md`

## `sources/perfetto/src/traced/probes/ftrace/printk_formats_parser.h`
Purpose: defines `PrintkEntry` and `PrintkMap`, a thin `FlatSet`-backed lookup structure keyed by address. `PrintkMap::at` returns `base::StringView`, avoiding copies on lookups.

Important symbols/configuration: `PrintkEntry` compares only by `address`, so duplicate addresses dedupe naturally; `insert` stores the first/only string per address via the set. Risks/study notes: `empty()` returns `size_t` rather than `bool`, which works but is a mildly odd interface; insertion semantics depend on `FlatSet` behavior for equal keys.
