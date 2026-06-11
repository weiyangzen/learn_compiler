# Research: sources/lttng-tools/src/common/trace-chunk.cpp

Source group: `group-007336-3c12b2c48cb0`
Grouped report: `Docs/researches/groups/group-007336-3c12b2c48cb0_research.md`

## `sources/lttng-tools/src/common/trace-chunk.cpp`
Large implementation of trace chunk lifecycle, directory/file ownership, naming, publishing, lookup, and deferred destruction. The core object tracks refcount, mutex, optional mode/id/timestamps/credentials/close command, directory handles, file lists, top-level subdirectories, and optional fd-tracker integration; registry elements embed chunks inside an RCU hash-table node.
Important behaviors include generated names from timestamps and chunk ids, owner vs user mode, credential-gated directory/file operations, rename/delete/move-to-completed close commands, fd-tracker-aware file-handle creation, and RCU-backed publication/lookup in `lttng_trace_chunk_registry`.
Integration role is central storage lifecycle management for local and remote trace outputs. Major risks are high complexity, concurrency across mutex/refcount/RCU domains, multiple ownership modes, many filesystem side effects, and compatibility-driven special cases such as anonymous chunks and no-op close command handling.
