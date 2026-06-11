# Research: sources/perfetto/python/test/resolver_unittest.py

Source group: `group-007481-30638ebdba30`
Grouped report: `Docs/researches/groups/group-007481-30638ebdba30_research.md`

## `sources/perfetto/python/test/resolver_unittest.py`
Purpose: unit tests for URI parsing, resolver recursion, metadata propagation, and constraint parsing.

Important symbols/configuration: defines `SimpleResolver` and `RecursiveResolver`, then validates `ResolverRegistry.resolve`, `parse_trace_uri`, `to_list`, `_cs_list`, `and_list`, `or_list`, and `_args_dict_from_uri` across equality and constraint operators.

Dependencies/integration: covers the resolver subsystem in isolation, with no trace processor backend.

Risks/study notes: tests confirm inner metadata overrides outer metadata for shared keys, matching `_merge_metadata()` semantics.
