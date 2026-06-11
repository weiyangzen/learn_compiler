# Research: sources/perfetto/include/perfetto/tracing/track_event_args.h

Source group: `group-007467-fd3bb2573b28`
Grouped report: `Docs/researches/groups/group-007467-fd3bb2573b28_research.md`

## `sources/perfetto/include/perfetto/tracing/track_event_args.h`
Purpose: helper arguments for inline flow annotations on track events.

- `internal::FlowImpl<Traits>` wraps a `flow_id_` and acts as a callable writing flow IDs into `EventContext`.
- Supported constructors: `ProcessScoped`, `FromPointer`, and `Global`, each with optional `named_scope` hashing via `Fnv1a`.
- `DefaultFlowTraits` emits `add_flow_ids`; `TerminatingFlowTraits` emits `add_terminating_flow_ids`.
- Public aliases: `perfetto::Flow` and `perfetto::TerminatingFlow`.
- Integration role: lets `TRACE_EVENT(..., perfetto::Flow::ProcessScoped(...))` add flow linkage without custom lambdas.
- Risk/study note: pointer-based flows can collide after object reuse; the comment explicitly recommends emitting a terminating flow from destructors.
