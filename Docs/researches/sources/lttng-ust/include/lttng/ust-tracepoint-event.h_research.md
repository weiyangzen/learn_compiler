# Research: sources/lttng-ust/include/lttng/ust-tracepoint-event.h

Source group: `group-007368-f3ffcbd44aa6`
Grouped report: `Docs/researches/groups/group-007368-f3ffcbd44aa6_research.md`

## `sources/lttng-ust/include/lttng/ust-tracepoint-event.h`
Purpose: master multi-pass generator for tracepoint provider code. It repeatedly re-includes the provider header under different macro definitions to validate provider names and name lengths, check template prototypes, unfold enums, enforce unsigned sequence lengths and supported array element types, generate signatures and metadata descriptors, compute payload sizes and alignments, prepare filter-stack data, emit probe callbacks for recorder/notifier/counter event types, attach optional loglevels/model URIs via weakrefs, build provider/event descriptor arrays, and auto-register probes through constructor/destructor wrappers. Dependencies span `ust-events.h`, `ust-ringbuffer-context.h`, `tracepoint.h`, `ust-endian.h`, `ust-compiler.h`, `ust-arch.h`, URCU, and the reset/write/nowrite helper headers; risks are extreme macro complexity, strict include-phase ordering, runtime abort on failed probe registration, and tight coupling to tracer ABI.
