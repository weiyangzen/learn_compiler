# Research: sources/perfetto/src/trace_processor/plugins/descendant/descendant_unittest.cc

Source group: `group-007530-edb6853ffa9b`
Grouped report: `Docs/researches/groups/group-007530-edb6853ffa9b_research.md`

## `sources/perfetto/src/trace_processor/plugins/descendant/descendant_unittest.cc`
Covers two key behaviors: `NULL` input yields an empty result, and a child instant slice at an uncle boundary is not misclassified as a descendant. These tests directly justify the extra boundary parent-chain walk in `descendant.cc`.
