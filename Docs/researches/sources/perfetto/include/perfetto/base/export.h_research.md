# Research: sources/perfetto/include/perfetto/base/export.h

Source group: `group-007461-f2770256ffd7`
Grouped report: `Docs/researches/groups/group-007461-f2770256ffd7_research.md`

## `sources/perfetto/include/perfetto/base/export.h`
- Defines `PERFETTO_EXPORT_COMPONENT` based on `PERFETTO_COMPONENT_BUILD` and `PERFETTO_IMPLEMENTATION`, delegating to public ABI export/import macros when building components.
- Integration is symbol-visibility control for shared/component builds. Study note: in non-component builds it collapses to empty unless pre-overridden.
