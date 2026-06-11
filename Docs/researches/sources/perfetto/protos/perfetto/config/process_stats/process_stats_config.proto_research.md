# Research: sources/perfetto/protos/perfetto/config/process_stats/process_stats_config.proto

Source group: `group-007472-7df230659b7c`
Grouped report: `Docs/researches/groups/group-007472-7df230659b7c_research.md`

## `sources/perfetto/protos/perfetto/config/process_stats/process_stats_config.proto`
Purpose: configures the `linux.process_stats` data source, which polls `/proc`-derived process and thread metadata/counters.

Important symbols/configuration:
- `Quirks` enum contains compatibility switches, notably `DISABLE_ON_DEMAND` to suppress ftrace-driven rescraping and deprecated `DISABLE_INITIAL_DUMP`.
- `scan_all_processes_on_start`, `record_thread_names`, `proc_stats_poll_ms`, and `proc_stats_cache_ttl_ms` shape baseline polling and emission behavior.
- Optional feature toggles add richer data: `scan_smaps_rollup`, `record_process_age`, `record_process_runtime`, `record_process_dmabuf_rss`.
- `resolve_process_fds` is explicitly deprecated/unmaintained.
- `reserved 7` and `reserved 8` preserve removed thread-time-in-state fields.

Dependencies/integration role:
- Embedded in `DataSourceConfig.process_stats_config`.
- Operationally tied to `/proc` files and, via `DISABLE_ON_DEMAND`, to the `linux.ftrace` data source.
- The comments describe Linux and Android permission/environment requirements rather than imports.

Risks:
- Several features are platform- or privilege-sensitive, especially `scan_smaps_rollup` and `record_process_dmabuf_rss`.
- Polling interval and cache TTL have semantic coupling; non-multiple TTLs are rounded down by implementation, which can surprise callers.
- Deprecated fields remain on the wire for compatibility, so consumers need to ignore them safely.
- Documentation typo “recoded” likely means “recorded”; harmless, but signals the schema comments are operational guidance rather than strict spec.

Study notes:
- This proto mixes high-level feature selection with low-level performance tuning; read comments carefully because many fields are only meaningful when `proc_stats_poll_ms` is set.
- The most important integration nuance is the special interaction with ftrace-driven process discovery.
