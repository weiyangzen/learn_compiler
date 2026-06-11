# Research: sources/perfetto/src/base/regex/BUILD.gn

Source group: `group-007484-1a5c652074d4`
Grouped report: `Docs/researches/groups/group-007484-1a5c652074d4_research.md`

## `sources/perfetto/src/base/regex/BUILD.gn`
- Purpose: GN component definition for regex abstraction and optional backend headers.
- Important symbols/config: `perfetto_component("regex")`, source list, feature gates `enable_perfetto_re2` and `enable_perfetto_pcre2`, public deps exposing base/ext headers and backend libraries.
- Dependencies: `perfetto.gni`, `perfetto_component.gni`, default deps, optional `re2` and `pcre2` GN targets.
- Integration role: build-time switchboard controlling which backend adapters are compiled and linked.
- Risks: backend availability is split between GN variables and C++ build flags; mismatches would surface as compile/link issues.
- Study notes: backend adapter headers are listed as sources because implementation is mostly header-only.
