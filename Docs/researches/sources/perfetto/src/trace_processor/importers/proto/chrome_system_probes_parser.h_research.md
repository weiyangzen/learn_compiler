# Research: sources/perfetto/src/trace_processor/importers/proto/chrome_system_probes_parser.h

Source group: `group-007513-ae564947eb25`
Grouped report: `Docs/researches/groups/group-007513-ae564947eb25_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/chrome_system_probes_parser.h`
Declares the Chrome process-stats parser, exposing only `ParseProcessStats`. Important stored configuration is the pre-interned `is_peak_rss_resettable_id_` arg name. Integration role is parser state holder bound to a `TraceProcessorContext`. The visible interface is intentionally narrow and Chrome-specific.
