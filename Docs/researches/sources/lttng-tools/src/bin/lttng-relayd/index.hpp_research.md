# Research: sources/lttng-tools/src/bin/lttng-relayd/index.hpp

Source group: `group-007314-291b65429b16`
Grouped report: `Docs/researches/groups/group-007314-291b65429b16_research.md`

## `sources/lttng-tools/src/bin/lttng-relayd/index.hpp`
- Purpose: declares the `relay_index` data structure and its lifecycle/flush APIs.
- Important symbols: back-reference `stream`, `index_file`, on-disk `index_data`, `total_size`, booleans `has_index_data/flushed/in_hash_table`, hash node `index_n`, and RCU head `rcu_node`.
- Dependencies/integration: depends on the common index-file layer and hashtable support; comments document that `index.lock` nests inside the stream lock and that refs are primarily taken by getters.
- Risks/study notes: the structure mixes transport-derived sequencing (`index_n.key`), file-output state, and deferred RCU destruction; reading call sites is necessary to understand which refs are “getter refs” versus self-refs held while an index is pending flush.
