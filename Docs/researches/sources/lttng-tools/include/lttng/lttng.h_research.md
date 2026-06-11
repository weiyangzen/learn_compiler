# Research: sources/lttng-tools/include/lttng/lttng.h

Source group: `group-007312-6699c63e4480`
Grouped report: `Docs/researches/groups/group-007312-6699c63e4480_research.md`

## `sources/lttng-tools/include/lttng/lttng.h`
Umbrella public header for liblttng-ctl plus a set of legacy/general-purpose APIs. It aggregates nearly every public sub-header and declares session-daemon connectivity, tracing start/stop, consumer URL setup, kernel tracer status, metadata regeneration, and some deprecated calls. Integration role is “single include” for consumers and compatibility surface for older applications. Risks are API sprawl and header churn: this file is broad, includes deprecated entry points, and couples many subsystems through one translation-unit include path.
