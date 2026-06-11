# Research: sources/perfetto/python/perfetto/trace_processor/platform.py

Source group: `group-007481-30638ebdba30`
Grouped report: `Docs/researches/groups/group-007481-30638ebdba30_research.md`

## `sources/perfetto/python/perfetto/trace_processor/platform.py`
Purpose: platform abstraction layer for resource lookup, binary download/caching, free-port selection, and default resolver registration.

Important symbols/configuration: `SHELL_URL` points to `https://get.perfetto.dev/trace_processor`. `get_shell_path()` optionally validates `bin_path`, otherwise caches the downloaded shell in tempdir and refreshes it if empty or older than 7 days. `get_bind_addr()` optionally allocates an ephemeral port. `default_resolver_registry()` seeds `PathUriResolver`.

Dependencies/integration: used by `TraceProcessor` and `load_shell` to decouple environment-specific behavior.

Risks/study notes: tempdir caching means concurrent writers or partial downloads can matter. The “find free port then close socket” pattern has a race before the subprocess binds.
