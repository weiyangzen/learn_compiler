# Research: sources/perfetto/src/tracing/interceptor.cc

Source group: `group-007553-b9e40f2a19bd`
Grouped report: `Docs/researches/groups/group-007553-b9e40f2a19bd_research.md`

## `sources/perfetto/src/tracing/interceptor.cc`
Purpose: out-of-line definitions for `InterceptorBase` types and the static registration entry point. `RegisterImpl()` delegates interceptor registration to `TracingMuxer`.

Important symbols/config: `InterceptorBase::~InterceptorBase()`, `ThreadLocalState::~ThreadLocalState()`, and `RegisterImpl(...)`. Dependency is mainly `internal::TracingMuxer`.

Integration notes: this is thin plumbing, but it establishes that interceptors are globally registered through muxer state rather than per-backend objects. Runtime behavior depends entirely on muxer-side storage and callback invocation.
