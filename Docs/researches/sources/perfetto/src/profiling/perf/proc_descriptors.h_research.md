# Research: sources/perfetto/src/profiling/perf/proc_descriptors.h

Source group: `group-007491-2189d9346ef3`
Grouped report: `Docs/researches/groups/group-007491-2189d9346ef3_research.md`

## `sources/perfetto/src/profiling/perf/proc_descriptors.h`
Declares the proc-fd abstraction boundary. `ProcDescriptorDelegate` receives `pid`, `uid`, `maps_fd`, and `mem_fd`; `ProcDescriptorGetter` supports synchronous or delayed lookup via `RequiresDelayedRequest()`. Two implementations are exposed: direct `/proc` opening and Android remote retrieval backed by `base::UnixSocket::EventListener`. Study note: this interface is central to keeping unwinding platform-specific privilege handling out of `PerfProducer`.
