# Research: sources/perfetto/src/android_stats/perfetto_atoms.h

Source group: `group-007483-c78133e71a74`
Grouped report: `Docs/researches/groups/group-007483-c78133e71a74_research.md`

## `sources/perfetto/src/android_stats/perfetto_atoms.h`
- Purpose: defines numeric enums mirrored from Android statsd atoms protobufs.
- Important symbols: `enum class PerfettoStatsdAtom` and `enum PerfettoTriggerAtom`, with comments tying values to `frameworks/proto_logging/stats/atoms.proto`.
- Dependencies/integration/risks/study notes: this is effectively ABI/config data, not logic. Main risk is numeric drift: any mismatch with the external proto enum breaks logging semantics silently because callers pass raw IDs into statsd.
