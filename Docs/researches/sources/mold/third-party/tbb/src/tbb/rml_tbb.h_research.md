# Research: sources/mold/third-party/tbb/src/tbb/rml_tbb.h

Source group: `group-007407-26a2771110fc`
Grouped report: `Docs/researches/groups/group-007407-26a2771110fc_research.md`

## `sources/mold/third-party/tbb/src/tbb/rml_tbb.h`
- Purpose: TBB-specific RML interfaces layered on top of `rml_base.h`.
- Important symbols/config: `tbb_server` extends `::rml::server` with `adjust_job_count_estimate` and Windows external-thread registration APIs; `tbb_client` adds `process(job&)`; `tbb_factory` stores function pointers for `make_server` and server-info callback and exposes `open/make_server/close`.
- Dependencies/integration/risk: used by `thread_dispatcher` via `governor::create_rml_server`. This is the typed boundary between TBB scheduler control and the generic RML layer. ABI risk is high because these are virtual interfaces plus dynamically loaded routines.
