# Research: sources/lttng-tools/src/bin/lttng-sessiond/recording-channel-configuration.cpp

Source group: `group-007321-5d5c2020db5b`
Grouped report: `Docs/researches/groups/group-007321-5d5c2020db5b_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/recording-channel-configuration.cpp`

Purpose: implementation of mutable operations and validation for recording channel configuration objects.

Important symbols/configuration:
- Exception constructors:
  - `event_rule_configuration_not_found_error`
  - `context_configuration_already_present_error`
- `recording_channel_configuration` constructor wires channel base-class settings plus recording-specific policies.
- `consumption_blocking_policy` constructor validates timeout presence:
  - timeout must exist iff mode is `TIMED`,
  - otherwise throws invalid-argument error.
- `set_enabled()`.
- `get_event_rule_configuration()` lookup by `lttng_event_rule` reference wrapper.
- `add_context()` preserves insertion order and rejects duplicates by `operator==`.
- `get_contexts()` returns ordered vector.

Dependencies:
- `recording-channel-configuration.hpp`, event rule internals, formatting/exception helpers.

Integration role:
- Core config object later traversed by `save.cpp` and likely used by session/domain orchestration code.

Risks:
- `add_event_rule_configuration()` is in the header and uses `unordered_map::emplace` without duplicate handling; this `.cpp` lookup assumes uniqueness.
- Event-rule map keys are reference wrappers to objects owned by the map values; that lifetime coupling is subtle.

Study notes:
- Context order is intentionally preserved because it affects trace record layout.
