# Research: sources/mold/third-party/tbb/src/tbb/thread_request_serializer.cpp

Source group: `group-007407-26a2771110fc`
Grouped report: `Docs/researches/groups/group-007407-26a2771110fc_research.md`

## `sources/mold/third-party/tbb/src/tbb/thread_request_serializer.cpp`
- Purpose: serializes aggregate worker-request deltas before forwarding them to `thread_dispatcher`, and layers mandatory-concurrency handling on top.
- Important symbols/config: `thread_request_serializer::{update,set_active_num_workers,limit_delta}` uses `my_pending_delta` as a pseudo-aggregator with base offset; `thread_request_serializer_proxy` tracks `my_num_mandatory_requests`, toggles `my_is_mandatory_concurrency_enabled`, and upgrades its RW lock when enabling/disabling forced worker availability.
- Dependencies/integration/risk: depends on `thread_dispatcher` and TBB mutex/rw_mutex types. Integration role is smoothing concurrent request updates from arenas/permit managers into RML job-count adjustments. Risk: the arithmetic encoding in `my_pending_delta` is non-obvious and size-sensitive; mandatory-concurrency transitions depend on correct upgrade-to-writer behavior.
