# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/graphs/partition.sql

Source group: `group-007526-1838b29d2e43`
Grouped report: `Docs/researches/groups/group-007526-1838b29d2e43_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/graphs/partition.sql`
Purpose: structurally partitions a tree into a forest by grouping key.

Important symbols/configuration: `tree_structural_partition_by_group(tree_table)` delegates to intrinsic `__intrinsic_structural_tree_partition`, rebinding outputs to `id`, `parent_id`, `group_key`.

Dependencies: dense tree IDs and intrinsic support.

Integration role: lets downstream analyses preserve within-group ancestry while severing cross-group edges.

Risks/study notes: comments explicitly warn about dense-ID assumptions and memory blowups.
