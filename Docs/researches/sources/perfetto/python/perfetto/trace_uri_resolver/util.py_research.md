# Research: sources/perfetto/python/perfetto/trace_uri_resolver/util.py

Source group: `group-007481-30638ebdba30`
Grouped report: `Docs/researches/groups/group-007481-30638ebdba30_research.md`

## `sources/perfetto/python/perfetto/trace_uri_resolver/util.py`
Purpose: shared utilities for resolver input normalization, trace streaming, and simple constraint-list formatting.

Important symbols/configuration: `MAX_BYTES_LOADED = 1 * 1024 * 1024` caps chunk size for `read_generator()`. `parse_trace_uri()` distinguishes paths from `prefix:args` URIs, including Windows-drive special-casing. `to_bool`, `to_list`, `_cs_list`, `and_list`, and `or_list` support resolver implementations.

Dependencies/integration: used by resolvers, registry, and path resolver.

Risks/study notes: `parse_trace_uri()` will reject single-character prefixes on non-Windows, which prevents ambiguity but may surprise custom resolver authors. `merge_dicts` is shallow.
