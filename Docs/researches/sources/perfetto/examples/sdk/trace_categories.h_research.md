# Research: sources/perfetto/examples/sdk/trace_categories.h

Source group: `group-007460-516e89ee64dd`
Grouped report: `Docs/researches/groups/group-007460-516e89ee64dd_research.md`

## `sources/perfetto/examples/sdk/trace_categories.h`
Declares the example’s TrackEvent categories using `PERFETTO_DEFINE_CATEGORIES`, with build-mode-dependent includes for internal headers versus amalgamated `<perfetto.h>`. The visible categories are `rendering`, `network.debug` tagged `debug`, and `audio.latency` tagged `verbose`; examples currently use only `rendering`. Study note: this header is the shared category ABI surface for multiple example binaries, so category naming/tagging consistency matters.
