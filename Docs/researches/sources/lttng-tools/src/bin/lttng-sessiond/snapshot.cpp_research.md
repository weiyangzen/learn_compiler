# Research: sources/lttng-tools/src/bin/lttng-sessiond/snapshot.cpp

Source group: `group-007322-45801937d585`
Grouped report: `Docs/researches/groups/group-007322-45801937d585_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/snapshot.cpp`
Implements snapshot object/output lifecycle: output ID allocation, output initialization from URIs, add/delete/find operations on the snapshot hash table, and destruction. Important symbols are `output_init()`, `snapshot_output_init[_with_uri]()`, `snapshot_add_output()`, `snapshot_delete_output()`, and `snapshot_find_output_by_{name,id}()`; dependencies include consumer cloning/network setup, URI parsing, URCU hash tables, and `DEFAULT_SNAPSHOT_NAME`. Integration role: bridges user-facing snapshot destinations into consumer-ready local/network outputs tracked per session. Risks/study notes: `snapshot_find_output_by_name()` uses `strncmp(..., strlen(name))`, so a prefix can match unintentionally; network outputs require exactly two URIs; object ownership relies on session locking plus RCU discipline.
