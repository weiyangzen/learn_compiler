# Research: sources/lttng-tools/src/bin/lttng/uprobe.cpp

Source group: `group-007327-2d0f7f34e901`
Grouped report: `Docs/researches/groups/group-007327-2d0f7f34e901_research.md`

## `sources/lttng-tools/src/bin/lttng/uprobe.cpp`
- Parses `--userspace-probe` style descriptions into `lttng_userspace_probe_location` objects, supporting ELF function lookups and SDT tracepoints.
- Key symbols are `walk_command_search_path()`, `warn_userspace_probe_syntax()`, and `parse_userspace_probe_opts()`. Dependencies include secure PATH lookup, path expansion helpers, string splitting/unescaping utilities, filesystem checks, and liblttng userspace probe location APIs.
- Integration role is ABI-relevant: it translates user strings into structured probe-location objects consumed by event rule creation. Risks/study notes: unsupported address/symbol+offset syntax is rejected explicitly, PATH walking trusts regular files/symlinks, and token-count-driven grammar is intentionally strict.
