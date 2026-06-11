# Research: sources/lttng-tools/src/common/hashtable/seed.cpp

Source group: `group-007333-bbcfb048ce0f`
Grouped report: `Docs/researches/groups/group-007333-bbcfb048ce0f_research.md`

## `sources/lttng-tools/src/common/hashtable/seed.cpp`
- Purpose: defines the exported global hashtable seed.
- Important symbols/config: `unsigned long lttng_ht_seed;`
- Dependencies/integration/risks: initialized lazily by `lttng_ht_new`. Very small but relevant for hashing consistency across the process.
