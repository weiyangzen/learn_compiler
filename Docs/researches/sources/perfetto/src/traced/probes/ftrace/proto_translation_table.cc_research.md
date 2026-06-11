# Research: sources/perfetto/src/traced/probes/ftrace/proto_translation_table.cc

Source group: `group-007550-cc9e68ace9a1`
Grouped report: `Docs/researches/groups/group-007550-cc9e68ace9a1_research.md`

## `sources/perfetto/src/traced/probes/ftrace/proto_translation_table.cc`
Purpose: core translation logic from tracefs format metadata into Perfetto’s `Event`/`Field` tables, generic event descriptors, page header layout, compact scheduler fast-path validation, and printk string lookup. It contains the type-inference machinery (`InferFtraceType`) and the merge pipeline that aligns static proto schema fields with runtime tracefs fields.

Important symbols/configuration: `GuessFtracePageHeaderSpec` hardcodes fallback header layouts with kernel-bitness inference from `uname`; `MergeFieldInfo` infers `FtraceFieldType`, copies offsets/sizes, and selects translation strategy; `Create` reads page header, event formats, special-cases unreadable `ftrace/print`, rewrites `funcgraph_*` `func` fields as symbol addresses, prunes unresolved events, validates compact sched formats, and loads `printk_formats`. Dynamic paths: `CreateGenericEventInternal` creates on-the-fly generic/kprobe events plus pb descriptors, storing them in `generic_evt_pb_descriptors_`. Risks/study notes: lots of behavior is permissive-by-design to survive kernel variation; regex-based type inference and fallback layouts are brittle points, but heavily tested.
