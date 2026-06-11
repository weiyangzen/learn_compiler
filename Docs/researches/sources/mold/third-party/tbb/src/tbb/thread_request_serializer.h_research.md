# Research: sources/mold/third-party/tbb/src/tbb/thread_request_serializer.h

Source group: `group-007407-26a2771110fc`
Grouped report: `Docs/researches/groups/group-007407-26a2771110fc_research.md`

## `sources/mold/third-party/tbb/src/tbb/thread_request_serializer.h`
- Purpose: declarations for request-aggregation helpers used to manage worker demand.
- Important symbols/config: abstract `thread_request_observer`, concrete `thread_request_serializer` with `my_total_request`, `my_pending_delta`, `my_soft_limit`, and `thread_request_serializer_proxy` with mandatory-request tracking.
- Dependencies/integration/risk: used by higher-level threading-control code to mediate worker-count changes before they hit `thread_dispatcher`. Study note: the design separates ordinary demand aggregation from “mandatory concurrency” so enqueue paths can force at least one worker even when soft limit is zero.
