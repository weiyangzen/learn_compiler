# Research: sources/perfetto/include/perfetto/tracing/BUILD.gn

Source group: `group-007465-f0e78582ac54`
Grouped report: `Docs/researches/groups/group-007465-f0e78582ac54_research.md`

## `sources/perfetto/include/perfetto/tracing/BUILD.gn`
GN file defining the main `tracing` public header target and its transitive proto/base dependencies. Important configuration is the large `public_deps` set on generated proto targets and the enumerated header sources, including `internal/*` public headers. Integration role is making the tracing C++ API consumable as a single GN target. Study note: some “internal” headers are deliberately installed/public because templates and macros expose them.
