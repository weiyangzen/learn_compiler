# Research: sources/perfetto/examples/shared_lib/example_shlib_track_event.c

Source group: `group-007460-516e89ee64dd`
Grouped report: `Docs/researches/groups/group-007460-516e89ee64dd_research.md`

## `sources/perfetto/examples/shared_lib/example_shlib_track_event.c`
C API TrackEvent example covering category definition macros, registered/named/counter tracks, flows, dynamic categories, timestamps, proto fields, nested tracks, and enable callbacks. Key symbols are `PERFETTO_TE_CATEGORIES_DEFINE`, `PerfettoTeNamedTrackRegister`, `PerfettoTeCounterTrackRegister`, `PerfettoTeCategorySetCallback`, and the many `PERFETTO_TE_*` extras that mirror the Rust `EventContext` features. Integration role is broad ABI exercise for the C high-level macros; risks are that it runs forever, depends on system backend enablement, and is primarily a coverage sample rather than a correctness test.
