# Research: sources/sysprof/src/libsysprof/sysprof-multi-symbolizer.h

Source group: `group-007636-3835035f8c79`
Grouped report: `Docs/researches/groups/group-007636-3835035f8c79_research.md`

## `sources/sysprof/src/libsysprof/sysprof-multi-symbolizer.h`
Purpose: public declaration for the composite symbolizer. Important symbols: manual type macros, `sysprof_multi_symbolizer_new()`, `sysprof_multi_symbolizer_take()`, and autoptr cleanup. Dependencies: public `sysprof-symbolizer.h`. Integration: external code can assemble ordered symbolizer pipelines. Study note: header uses manual macros instead of `G_DECLARE_FINAL_TYPE`, unlike many newer headers nearby.
