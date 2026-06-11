# Research: sources/perfetto/src/android_internal/statsd_logging.h

Source group: `group-007482-2f4ef81cd275`
Grouped report: `Docs/researches/groups/group-007482-2f4ef81cd275_research.md`

## `sources/perfetto/src/android_internal/statsd_logging.h`
Exports the two statsd logging functions and imports `src/android_stats/perfetto_atoms.h` for enum types `PerfettoStatsdAtom` and `PerfettoTriggerAtom`. This is one of the few internal headers that depends on another Perfetto header because it is just enum/type sharing, not code linkage. Study note: enums are part of the logging ABI.
