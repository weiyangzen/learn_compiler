# Research: sources/perfetto/python/perfetto/trace_uri_resolver/resolver.py

Source group: `group-007481-30638ebdba30`
Grouped report: `Docs/researches/groups/group-007481-30638ebdba30_research.md`

## `sources/perfetto/python/perfetto/trace_uri_resolver/resolver.py`
Purpose: base abstraction and URI parsing machinery for pluggable trace resolvers.

Important symbols/configuration: defines `TraceUri`, `TraceGenerator`, `TraceContent`, generic `ConstraintClass` with operators, `Constraint` helper aliases, and `TraceUriResolver` with nested `Result`. `from_trace_uri()` introspects `__init__` type hints and `_args_dict_from_uri()` to map URI syntax into constructor kwargs.

Dependencies/integration: depends on `util.parse_trace_uri`; concrete resolvers subclass this and are registered in `ResolverRegistry`.

Risks/study notes: `TraceUriResolver.Result.__init__(metadata: Dict[str, str] = dict())` uses a mutable default. URI parsing supports operator constraints only when the constructor type hints expose `ConstraintClass` in their union.
