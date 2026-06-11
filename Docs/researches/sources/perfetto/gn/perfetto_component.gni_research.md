# Research: sources/perfetto/gn/perfetto_component.gni

Source group: `group-007460-516e89ee64dd`
Grouped report: `Docs/researches/groups/group-007460-516e89ee64dd_research.md`

## `sources/perfetto/gn/perfetto_component.gni`
Template abstracting whether a logical component becomes a `source_set` or a `static_library`, mainly for build-generator use where other systems cannot model GN `source_set`s directly. The interesting behavior is output-name mangling when `static_library` is used to avoid filename collisions. Integration role is structural: it affects how many downstream libraries are materialized and linked, which matters for generator correctness and ODR boundaries.
