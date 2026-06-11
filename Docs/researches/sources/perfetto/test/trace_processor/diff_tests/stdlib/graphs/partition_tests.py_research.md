# Research: sources/perfetto/test/trace_processor/diff_tests/stdlib/graphs/partition_tests.py

Source group: `group-007568-cf3506f4c982`
Grouped report: `Docs/researches/groups/group-007568-cf3506f4c982_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/graphs/partition_tests.py`
- Purpose/integration: focused coverage for `graphs.partition`, specifically `tree_structural_partition_by_group!(foo)`, showing how a tree is re-parented when `group_key` boundaries split structural ownership.
- Risks/study notes: only one topology is covered, so this is more of a semantic exemplar than exhaustive validation; the output makes the key contract clear: nodes can become new roots when their group diverges from ancestors.
