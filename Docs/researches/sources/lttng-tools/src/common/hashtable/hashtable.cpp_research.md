# Research: sources/lttng-tools/src/common/hashtable/hashtable.cpp

Source group: `group-007333-bbcfb048ce0f`
Grouped report: `Docs/researches/groups/group-007333-bbcfb048ce0f_research.md`

## `sources/lttng-tools/src/common/hashtable/hashtable.cpp`
- Purpose: implements LTTng’s typed wrapper around URCU lock-free hash tables.
- Important symbols/config: `lttng_ht_new/destroy`, typed node init/free helpers, add/lookup/delete/count APIs, and type-specific match/hash dispatch based on `lttng_ht_type`. Global seed initialization is protected by `seed_lock`.
- Dependencies/integration/risks: depends heavily on URCU (`cds_lfht_*`, read-side guards) and hashing helpers in `utils.cpp`. Integration role is shared infrastructure for concurrent maps. Study note: lookup requires external RCU read lock per comment, while modification helpers take a read lock internally to protect against ABA.
