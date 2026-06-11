# Research: sources/lttng-tools/src/bin/lttng-sessiond/commands/get-channel-memory-usage.cpp

Source group: `group-007317-f71ce9b8f87d`
Grouped report: `Docs/researches/groups/group-007317-f71ce9b8f87d_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/commands/get-channel-memory-usage.cpp`
Purpose: small command helper that exposes per-channel memory-usage queries through the session/orchestrator model.

Important symbols/configuration: `validate_agent_channel_name()` enforces that agent domains only accept their fixed default channel names. `get_channel_memory_usage()` rejects kernel-space queries, allows UST and agent domains, resolves the channel config from `session->get_domain(domain)`, then delegates to `session->get_ust_orchestrator().get_channel_memory_usage()`.

Dependencies: uses `DEFAULT_*_CHANNEL_NAME` constants, `lttng::domain_class`, session config lookup, the UST orchestrator API, and exception/logging helpers.

Integration role: thin validation/adaptation layer between higher-level command handling and the UST orchestrator’s memory accounting implementation.

Risks: kernel domain is hard-failed as unsupported, so callers must branch before use. Agent-domain support is intentionally narrow and tied to hard-coded channel naming rules. Any missing channel raises through config lookup rather than being normalized locally.

Study notes: useful for understanding how new memory-management features are intentionally scoped to UST-side channels even when surfaced through multiple logical domains.
