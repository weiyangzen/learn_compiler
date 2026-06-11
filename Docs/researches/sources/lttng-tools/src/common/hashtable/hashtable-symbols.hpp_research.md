# Research: sources/lttng-tools/src/common/hashtable/hashtable-symbols.hpp

Source group: `group-007333-bbcfb048ce0f`
Grouped report: `Docs/researches/groups/group-007333-bbcfb048ce0f_research.md`

## `sources/lttng-tools/src/common/hashtable/hashtable-symbols.hpp`
- Purpose: prefixes URCU lock-free hashtable symbols to avoid collisions.
- Important symbols/config: macro remaps for `cds_lfht_*` and related internals such as `_cds_lfht_new`.
- Dependencies/integration/risks: build-time symbol hygiene only; critical when bundling/linking against shared URCU-derived code.
