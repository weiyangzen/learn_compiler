# Research: sources/perfetto/src/trace_processor/plugins/ancestor/ancestor_unittest.cc

Source group: `group-007529-a193fe8a0faf`
Grouped report: `Docs/researches/groups/group-007529-a193fe8a0faf_research.md`

## `sources/perfetto/src/trace_processor/plugins/ancestor/ancestor_unittest.cc`
Tests null-constraint handling for both slice and stack-profile-callsite modes by ensuring a NULL input returns an empty dataframe even when storage is non-empty. This validates `Run`’s early-null path rather than traversal semantics. Missing coverage includes valid ancestor chains, invalid ids, ordering, and error messages.
