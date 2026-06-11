# Research: sources/perfetto/src/android_internal/statsd.h

Source group: `group-007482-2f4ef81cd275`
Grouped report: `Docs/researches/groups/group-007482-2f4ef81cd275_research.md`

## `sources/perfetto/src/android_internal/statsd.h`
Defines callback reason constants, `AtomCallback` signature, and exported add/remove/flush functions. Purpose is a C ABI bridge for statsd atom subscriptions. Study note: callback payload ownership/lifetime is not documented here, so callers need the underlying platform contract.
