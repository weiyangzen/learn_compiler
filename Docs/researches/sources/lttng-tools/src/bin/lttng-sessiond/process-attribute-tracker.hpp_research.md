# Research: sources/lttng-tools/src/bin/lttng-sessiond/process-attribute-tracker.hpp

Source group: `group-007321-5d5c2020db5b`
Grouped report: `Docs/researches/groups/group-007321-5d5c2020db5b_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/process-attribute-tracker.hpp`

Purpose: typed tracking-policy container for process attribute filters (pid/vpid/uid/gid variants) used by session/domain configuration.

Important symbols/configuration:
- `tracking_policy`: `INCLUDE_ALL`, `EXCLUDE_ALL`, `INCLUDE_SET`.
- `resolved_process_attr_value<IntegralType>`:
  - stores resolved numeric ID,
  - optional original name,
  - compares/orders only by numeric ID.
- Exceptions:
  - `process_attribute_already_tracked`
  - `process_attribute_not_tracked`
- `process_attribute_tracker<ValueType>`:
  - owns a `std::set<ValueType> _inclusion_set`,
  - policy changes clear the set,
  - `add/remove/contains/inclusion_set/is_tracked`.
- Concrete aliases for pid/vpid/uid/vuid/gid/vgid trackers.

Dependencies:
- `common/exception.hpp`, `common/format.hpp`, `vendor/optional.hpp`, `fmt` formatter specialization for `tracking_policy`.

Integration role:
- Provides the in-memory filter model later serialized by `save.cpp`.

Risks:
- `add/remove/contains/inclusion_set` rely on `LTTNG_ASSERT(_policy == INCLUDE_SET)`; wrong API use is a hard assertion, not a recoverable error.
- UID/GID tracker deduplication by numeric ID discards distinction between a numeric input and a named input once stored.

Study notes:
- The comparison semantics intentionally preserve legacy “root” == `uid 0` behavior.
- The `fmt::formatter` at file end supports readable diagnostics.
