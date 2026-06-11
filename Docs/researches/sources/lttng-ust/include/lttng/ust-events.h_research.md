# Research: sources/lttng-ust/include/lttng/ust-events.h

Source group: `group-007368-f3ffcbd44aa6`
Grouped report: `Docs/researches/groups/group-007368-f3ffcbd44aa6_research.md`

## `sources/lttng-ust/include/lttng/ust-events.h`
Purpose: central public ABI for event/provider/type/channel/session metadata shared between generated probes and the tracer. Key content includes provider version constants, event field/type descriptors, enum descriptors, extensible structs for `lttng_ust_tracepoint_class`, `lttng_ust_event_desc`, `lttng_ust_probe_desc`, public event/channel/session “inheritance by composition” structs, filter/notification/counter callbacks, probe register/unregister APIs, and `lttng_ust_get_chan_common_from_event_common()`. Integration role is the core metadata model consumed by the multi-pass generator in `ust-tracepoint-event.h`; risk is very high ABI sensitivity and a large function-pointer surface.
