# Research: sources/lttng-tools/src/common/hashtable/hashtable.hpp

Source group: `group-007333-bbcfb048ce0f`
Grouped report: `Docs/researches/groups/group-007333-bbcfb048ce0f_research.md`

## `sources/lttng-tools/src/common/hashtable/hashtable.hpp`
- Purpose: declares the typed hashtable wrapper API and node/container helpers.
- Important symbols/config: `lttng_ht`, `lttng_ht_iter`, typed node structs for string/ulong/u64/two-u64 keys, add/replace APIs, `lttng_ht_iter_get_node`, and `lttng_ht_node_container_of`.
- Dependencies/integration/risks: exposes RAII-friendly `uptr` and deleter, but lifetime of stored nodes remains caller-managed. The template helpers assume node layout inheritance stays stable.
