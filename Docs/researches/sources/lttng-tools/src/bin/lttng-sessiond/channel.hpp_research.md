# Research: sources/lttng-tools/src/bin/lttng-sessiond/channel.hpp

Source group: `group-007316-930a3a60eae5`
Grouped report: `Docs/researches/groups/group-007316-930a3a60eae5_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/channel.hpp`
- Purpose: declares the default-channel factory.
- Important symbols: `channel_new_default_attr(lttng_domain_type, lttng_buffer_type)`.
- Dependencies: kernel/UST trace headers and control-memory wrappers.
- Integration role: thin C++/C boundary header for code that needs default channel attributes without including the implementation.
- Risks and study notes: no ownership commentary here, so callers need to know `lttng_channel_uptr` semantics from `common/ctl/memory.hpp`.
