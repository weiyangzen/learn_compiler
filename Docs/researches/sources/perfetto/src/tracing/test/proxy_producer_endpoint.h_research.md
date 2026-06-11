# Research: sources/perfetto/src/tracing/test/proxy_producer_endpoint.h

Source group: `group-007560-310db60e814e`
Grouped report: `Docs/researches/groups/group-007560-310db60e814e_research.md`

## `sources/perfetto/src/tracing/test/proxy_producer_endpoint.h`
Declares the proxy endpoint used to swap a real backend in and out without changing call sites. Important detail: ownership stays external (`backend_` is raw), so lifetime discipline is entirely on tests.
