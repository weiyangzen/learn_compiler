# Research: sources/lttng-tools/src/bin/lttng-sessiond/map-channel-configuration.hpp

Source group: `group-007319-791670c897c6`
Grouped report: `Docs/researches/groups/group-007319-791670c897c6_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/map-channel-configuration.hpp`
- Purpose: declares immutable configuration objects for tracer-backed “map channels” in recording sessions.
- Important symbols: `map_channel_configuration` with `key_type_t` (`STRING`, `INDEX`), `value_type_t`, `update_policy_t` (`PER_EVENT`, `PER_RULE_MATCH`), `dead_group_policy_t` (`DROP`, `SUM_INTO_SHARED`), plus `name`, `max_entry_count`, and `buffer_ownership`.
- Dependencies/configuration: includes `channel-configuration.hpp` for `ownership_model_t`; provides `fmt` formatters for enums and the full object.
- Integration role: schema layer for newer map/counter features, including event-notifier error accounting and tracer-owned string/index key semantics.
- Risks/study notes: comments are the key documentation here; `max_entry_count` is mutable while most fields are const, suggesting controlled resizing or post-construction adjustment by visible callers elsewhere.
