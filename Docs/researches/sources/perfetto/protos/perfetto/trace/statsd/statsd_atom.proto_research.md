# Research: sources/perfetto/protos/perfetto/trace/statsd/statsd_atom.proto

Source group: `group-007477-011ef96044b2`
Grouped report: `Docs/researches/groups/group-007477-011ef96044b2_research.md`

## `sources/perfetto/protos/perfetto/trace/statsd/statsd_atom.proto`
Purpose: wraps one or more Android statsd atoms for efficient trace injection. Important symbols: empty placeholder `Atom` and `StatsdAtom` with repeated `atom` and `timestamp_nanos` arrays of matching cardinality. Integration role: `TracePacket.statsd_atom`. Risks/study: the message intentionally avoids importing Android’s massive `atoms.proto`; correctness depends on out-of-band compatibility with `shell_data.proto` and external atom encoding.
