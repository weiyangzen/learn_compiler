# Research: sources/perfetto/python/perfetto/trace_uri_resolver/registry.py

Source group: `group-007481-30638ebdba30`
Grouped report: `Docs/researches/groups/group-007481-30638ebdba30_research.md`

## `sources/perfetto/python/perfetto/trace_uri_resolver/registry.py`
Purpose: normalizes heterogeneous trace references into generator/metadata pairs and recursively resolves nested resolvers/URIs.

Important symbols/configuration: `TraceReference`/`TraceListReference` unions define accepted inputs. `ResolverRegistry` holds `PREFIX -> resolver class`, `register()`, `resolve()`, and `_resolve_ref()`. `_merge_metadata()` merges outer then inner metadata, allowing inner keys to override.

Dependencies/integration: depends on `util.parse_trace_uri`, `util.read_generator`, resolver base types, and is central to `TraceProcessor` input handling.

Risks/study notes: `_resolver_from_uri()` directly indexes `self.registry[resolver_name]`, so unknown prefixes become `KeyError`. Constructor uses `resolvers: List[...] = []`, another shared mutable default pattern.
