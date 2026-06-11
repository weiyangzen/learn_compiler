# Research: sources/perfetto/src/trace_processor/trace_processor_storage_impl.h

Source group: `group-007538-cc9150536e7f`
Grouped report: `Docs/researches/groups/group-007538-cc9150536e7f_research.md`

## `sources/perfetto/src/trace_processor/trace_processor_storage_impl.h`
- Purpose: declares the storage-side implementation class and its lifecycle hooks.
- Important symbols: `Parse`, `Flush`, `NotifyEndOfFile`, `OnPushDataToSorter`, `OnEventsFullyExtracted`, `DestroyContext`, `context()`.
- State/configuration: owns `trace_hash_`, `context_`, unrecoverable parse state, EOF flag, remaining hash budget, and optional `ForwardingTraceParser`.
- Dependencies: `TraceProcessorStorage`, `TraceProcessorContext`, FNV hasher, trace blob view.
- Integration role: establishes the protected base state reused by `TraceProcessorImpl`.
- Risks/study notes: `context()` exposes mutable internals, so derived classes can easily create tight coupling to parsing state lifetime.
