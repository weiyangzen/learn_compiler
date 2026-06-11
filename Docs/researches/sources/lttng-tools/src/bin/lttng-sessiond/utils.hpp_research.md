# Research: sources/lttng-tools/src/bin/lttng-sessiond/utils.hpp

Source group: `group-007324-5c439e7a1508`
Grouped report: `Docs/researches/groups/group-007324-5c439e7a1508_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/utils.hpp`
- Purpose: declares the small utility API used by sessiond code.
- Important symbols: `notify_thread_pipe`, `loglevels_match`, and `consumer_output_get_base_path`; `get_home_dir()` is declared here but not implemented in the provided slice.
- Dependencies/integration: forward-declares `lttng_ht` and `consumer_output`.
- Risks/study notes: this header is intentionally thin; missing implementations elsewhere should be expected for non-visible declarations.
