# Research: sources/perfetto/src/trace_processor/tables/memory_tables.py

Source group: `group-007537-e6adf2c8c22a`
Grouped report: `Docs/researches/groups/group-007537-e6adf2c8c22a_research.md`

## `sources/perfetto/src/trace_processor/tables/memory_tables.py`
Purpose: declares memory snapshot graph tables. Important symbols: `MEMORY_SNAPSHOT_TABLE`, `PROCESS_MEMORY_SNAPSHOT_TABLE`, `MEMORY_SNAPSHOT_NODE_TABLE`, and `MEMORY_SNAPSHOT_EDGE_TABLE`; nodes use `CppSelfTableId` for hierarchy and store both `size` and `effective_size` plus optional `arg_set_id`. Dependencies: snapshots link to `TRACK_TABLE`, process snapshots to snapshots, nodes to process snapshots, edges to source/target nodes. Integration role: models snapshot-level process memory trees and inter-node edges for later SQL analysis. Risks/study notes: documentation is mostly blank, so semantics must be inferred from names only; all significant reads are post-finalization, implying construction happens before query stability.
