# Research: sources/perfetto/src/trace_processor/plugins/winscope_importer/viewcapture_args_parser.cc

Source group: `group-007533-840bb0011f33`
Grouped report: `Docs/researches/groups/group-007533-840bb0011f33_research.md`

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/viewcapture_args_parser.cc`
- Purpose: specialized `ArgsParser` that de-interns ViewCapture string iid fields during arg emission and optionally writes resolved strings into snapshot/view rows.
- Important symbols: overrides `AddInteger`/`AddUnsignedInteger`; `TryAddDeinternedString` detects keys ending in `_iid`, writes a sibling arg without the suffix, records iid-to-string mapping in `flat_key_to_iid_args`, and increments stats on lookup failure; templated `DeinternString` wrappers support row-column setters.
- Dependencies: interned-data pbzero, packet-sequence state lookup, stats tracker, trace storage/string pool.
- Integration role: enables both ergonomic args and a persistent interned-data side table for ViewCapture traces.
- Risks: on missing interned string it writes an error marker arg but returns `false`, so caller then also writes the numeric iid via base `ArgsParser`, producing dual representations by design or accident.
- Study notes: only a fixed set of suffixes is supported (`class_name_iid`, `package_name_iid`, `view_id_iid`, `window_name_iid`, `content_description_iid`, `text_iid`).
