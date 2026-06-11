# Research: sources/perfetto/python/perfetto/trace_uri_resolver/path.py

Source group: `group-007481-30638ebdba30`
Grouped report: `Docs/researches/groups/group-007481-30638ebdba30_research.md`

## `sources/perfetto/python/perfetto/trace_uri_resolver/path.py`
Purpose: built-in resolver that treats a URI/path argument as a local file-backed trace.

Important symbols/configuration: `PathUriResolver` subclasses `TraceUriResolver`, leaves `PREFIX = None`, stores `path`, and returns one `Result` with `util.file_generator(self.path)` plus metadata `{'_path': self.path}`. `from_trace_uri()` ignores structured parsing and passes the raw arg string as a path.

Dependencies/integration: registered by default in `PlatformDelegate.default_resolver_registry()`. Supplies `_path` metadata used by tests and batch APIs.

Risks/study notes: `PREFIX=None` is deliberate because plain filesystem paths are detected outside prefix-based URI dispatch. No path validation occurs until the generator opens the file.
