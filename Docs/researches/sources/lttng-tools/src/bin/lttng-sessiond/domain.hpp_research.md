# Research: sources/lttng-tools/src/bin/lttng-sessiond/domain.hpp

Source group: `group-007318-449f24e3619d`
Grouped report: `Docs/researches/groups/group-007318-449f24e3619d_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/domain.hpp`
- Purpose: owns per-domain session configuration: recording channels, map channels, metadata channel defaults, and applicable process-attribute trackers.
- Important symbols: `domain::add_channel/get_channel/remove_channel`, analogous map-channel methods, tracker accessors, `has_non_default_channel()`, and `_validate_channel()` which enforces kernel-domain constraints (no blocking timeout, per-CPU buffers only).
- Dependencies: configuration types for channels/maps/trackers, `common/domain.hpp` domain class enum, defaults, unique/container helpers, and optional.
- Integration role: this is the persistent configuration container that orchestrators consume; it distinguishes kernel/user-space tracker availability at construction time.
- Risks: move constructor exists but move assignment is deleted, preserving object address stability; pointer-identity lookup assumptions in orchestrators mean channels must not be copied/moved after insertion; kernel-only tracker access is runtime-asserted, not type-restricted.
- Study notes: read this with `domain-orchestrator.hpp` to understand the config/runtime split.
