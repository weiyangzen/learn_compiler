# Research: sources/lttng-tools/src/bin/lttng-sessiond/tracker.cpp

Source group: `group-007322-45801937d585`
Grouped report: `Docs/researches/groups/group-007322-45801937d585_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/tracker.cpp`
Implements `process_attr_tracker`, a policy + inclusion-set tracker backed by a userspace RCU lock-free hash table. Important symbols are `process_attr_tracker_create/destroy`, `process_attr_tracker_set_tracking_policy()`, lookup helpers, inclusion-set add/remove/get, and `process_attr_tracker_value_node`; dependencies include common tracker value copy/hash/equality APIs, LFHT, dynamic pointer arrays, and RCU deferred free. Integration role: session-side process attribute filtering state. Risks/study notes: most mutators assume caller holds the session mutex; changing policy clears and recreates the set; `get_inclusion_set()` copies values out, so memory cost scales with set size.
