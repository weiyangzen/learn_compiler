# Research: sources/lttng-tools/src/bin/lttng-sessiond/channel.cpp

Source group: `group-007316-930a3a60eae5`
Grouped report: `Docs/researches/groups/group-007316-930a3a60eae5_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/channel.cpp`
- Purpose: creates default `lttng_channel` attributes for different domains and buffer ownership models.
- Important symbols: `channel_new_default_attr()` allocates a channel, fills default overwrite/tracefile settings, selects domain-specific subbuffer sizes/counts/timers/output policies, sets extended attributes like blocking timeout and monitor/watchdog timers, and assigns default channel names.
- Dependencies: sessiond defaults/macros, `lttng_channel_create_internal()`, domain/buffer enums, and helper functions like `default_get_kernel_channel_subbuf_size()`.
- Integration role: central default-channel policy for both kernel and UST/agent domains before later orchestration code applies user overrides.
- Risks: invalid domain returns `nullptr`; invalid `snprintf` path leaks through early return; UST agent-like domains reuse the common UST branch except for default channel name.
- Study notes: the final comment documents that previous `channel_ust_create()` logic was moved into the UST domain orchestrator, so this file now only handles default attribute synthesis.
