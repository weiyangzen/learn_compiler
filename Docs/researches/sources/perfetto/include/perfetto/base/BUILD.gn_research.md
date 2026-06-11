# Research: sources/perfetto/include/perfetto/base/BUILD.gn

Source group: `group-007461-f2770256ffd7`
Grouped report: `Docs/researches/groups/group-007461-f2770256ffd7_research.md`

## `sources/perfetto/include/perfetto/base/BUILD.gn`
- Declares the public `source_set("base")` headers under `include/perfetto/base` and exports `../public:base`.
- Integration role is packaging: it makes these headers part of the stable include surface. Study note: this file has no implementation sources, so many APIs here are declarations/macros only.
