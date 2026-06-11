# Research: sources/lttng-tools/src/bin/lttng-sessiond/snapshot.hpp

Source group: `group-007322-45801937d585`
Grouped report: `Docs/researches/groups/group-007322-45801937d585_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/snapshot.hpp`
Defines the in-memory ABI for snapshot state: `snapshot_output` carries IDs, size limit, counters, consumer destination, timestamp text, and hash-table node; `snapshot` tracks next ID, count, global snapshot count, and output hash table. Integration role: shared state backing snapshot commands and serialization toward consumers. Study note: `datetime[16]` is fixed-size and documented as `<date>-<time>`, so callers must respect that compact format.
