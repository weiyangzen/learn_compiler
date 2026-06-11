# Research: sources/lttng-tools/src/common/compat/path.hpp

Source group: `group-007328-aada53eb3ccf`
Grouped report: `Docs/researches/groups/group-007328-aada53eb3ccf_research.md`

## `sources/lttng-tools/src/common/compat/path.hpp`
- Purpose: exposes build-platform preferred path separator.
- Important symbols: `LTTNG_PATH_SEPARATOR`.
- Dependencies/integration: trivial portability helper for path formatting code.
- Risks/study notes: only captures separator character, not broader path semantics.
