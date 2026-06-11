# Research: sources/perfetto/src/trace_processor/importers/etm/util.cc

Source group: `group-007505-69fa6f7d5dda`
Grouped report: `Docs/researches/groups/group-007505-69fa6f7d5dda_research.md`

## `sources/perfetto/src/trace_processor/importers/etm/util.cc`
Purpose: string conversion helpers for OpenCSD enums plus reverse lookup for generic element types. The `ToString(ocsd_gen_trc_elem_t)` switch also statically checks compatibility with `ElementTypeMask`.
Integration: used when persisting or querying ETM metadata in readable form. Risks/study notes: reverse mapping exists only for element types, not ISA/profile/etc.; unsupported enum values hard-fail via `PERFETTO_CHECK(false)`.
