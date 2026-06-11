# Research: sources/lttng-tools/src/bin/lttng-sessiond/recording-channel-configuration.hpp

Source group: `group-007321-5d5c2020db5b`
Grouped report: `Docs/researches/groups/group-007321-5d5c2020db5b_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/recording-channel-configuration.hpp`

Purpose: declaration of per-recording-channel configuration, policies, event rules, and attached contexts.

Important symbols/configuration:
- Enums:
  - `buffer_allocation_policy_t`: `PER_CPU`, `PER_CHANNEL`
  - `buffer_preallocation_policy_t`: `PREALLOCATE`, `ON_DEMAND`
- `consumption_blocking_policy` with `mode::{NONE,TIMED,UNBOUNDED}` and optional timeout.
- `recording_channel_configuration` inherits `channel_configuration`, always reports `channel_type_t::DATA`.
- Public state includes timer options, reclaim-age policy, tracefile limits, enabled flag.
- `event_rules`:
  - `unordered_map<reference_wrapper<const lttng_event_rule>, uptr, ..., lttng_event_rule_ref_equal>`.
- Private `_contexts` preserves context order.
- `fmt::formatter` specializations for policy enums and full channel formatting.

Dependencies:
- `channel-configuration.hpp`, `context-configuration.hpp`, `event-rule-configuration.hpp`, liblttng event-rule internals, `optional`.

Integration role:
- Shared representation for modern session/domain configuration; serialization code in `save.cpp` consumes it directly.

Risks:
- Exposed `event_rules` container is mutable public state, so invariants are not strongly encapsulated.
- Formatter for full channel prints many fields but omits watchdog/reclaim settings, so logs are not a complete serialization.

Study notes:
- The channel owns contexts and event-rule configuration objects via `unique_ptr`; map keys point into those owned objects.
