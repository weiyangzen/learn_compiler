# Research: sources/perfetto/protos/perfetto/config/statsd/atom_ids.proto

Source group: `group-007473-5d893d56424b`
Grouped report: `Docs/researches/groups/group-007473-5d893d56424b_research.md`

## `sources/perfetto/protos/perfetto/config/statsd/atom_ids.proto`
Huge generated `AtomId` enum mirroring upstream Android statsd atom field IDs. It is intentionally data-heavy and behavior-light, serving as a typed allowlist/selector space for other configs. Main risks are upstream skew and accidental renumbering; study it as generated ABI, not hand-maintained business logic.
