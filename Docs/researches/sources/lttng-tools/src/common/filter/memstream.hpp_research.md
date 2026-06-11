# Research: sources/lttng-tools/src/common/filter/memstream.hpp

Source group: `group-007333-bbcfb048ce0f`
Grouped report: `Docs/researches/groups/group-007333-bbcfb048ce0f_research.md`

## `sources/lttng-tools/src/common/filter/memstream.hpp`
- Purpose: provides `lttng_fmemopen`, using native `fmemopen` when available or a temporary-file fallback otherwise.
- Important symbols/config: `LTTNG_HAVE_FMEMOPEN` controls the path. Fallback only supports `"rb"` mode, writes the buffer into `/tmp/lttng-tmp-XXXXXX`, rewinds, and unlinks the temp file.
- Dependencies/integration/risks: used where parser code wants a `FILE*` over in-memory data. Risk: fallback has filesystem dependency and only read-mode support; callers assuming full `fmemopen` semantics will be wrong on non-supporting systems.
