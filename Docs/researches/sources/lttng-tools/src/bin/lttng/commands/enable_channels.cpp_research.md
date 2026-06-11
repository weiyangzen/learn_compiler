# Research: sources/lttng-tools/src/bin/lttng/commands/enable_channels.cpp

Source group: `group-007325-e085861762a3`
Grouped report: `Docs/researches/groups/group-007325-e085861762a3_research.md`

## `sources/lttng-tools/src/bin/lttng/commands/enable_channels.cpp`
- Purpose: implements `lttng enable-channel`, configuring channel attributes and enabling one or more event record channels.
- Important symbols/configuration: mutable global `chan_opts`; domain/buffer ownership/allocation/preallocation options; timer structs for monitor/watchdog; `auto_reclaim_memory_strategy`; `set_default_attr()`, `system_has_memory_for_channel_buffers()`, and `enable_channel()`.
- Dependencies: `lttng_channel_create/destroy`, channel setters for monitor/watchdog/blocking timeout/allocation/preallocation/automatic reclamation, session listing wrappers, kernel tracer status reporting, memory availability checks, and MI channel output.
- Integration role: this is the most configuration-heavy channel command. It merges explicit CLI values with domain defaults, enforces domain-specific capability rules, estimates memory usage, and then enables each requested channel.
- Risks: complex option matrix increases chance of invalid combinations; memory requirement calculation uses session snapshot mode as an additive term in bytes, which deserves scrutiny when interpreting semantics; several checks are domain-specific and scattered; still uses `strtok`; global mutable state is extensive.
- Study notes: this file is central for understanding LTTng channel ABI knobs exposed by the CLI. The distinction between buffer ownership (`per-uid`/`per-pid`/global), allocation policy, preallocation, and blocking/reclaim behavior is encoded here rather than abstracted.
