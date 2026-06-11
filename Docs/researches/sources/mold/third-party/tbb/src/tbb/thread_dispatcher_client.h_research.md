# Research: sources/mold/third-party/tbb/src/tbb/thread_dispatcher_client.h

Source group: `group-007407-26a2771110fc`
Grouped report: `Docs/researches/groups/group-007407-26a2771110fc_research.md`

## `sources/mold/third-party/tbb/src/tbb/thread_dispatcher_client.h`
- Purpose: thin arena adapter stored in `thread_dispatcher` priority lists.
- Important symbols/config: wraps an `arena&` plus ABA epoch; forwards `try_join`, `is_joinable`, `process`, `priority_level`, `references`, and `has_request`.
- Dependencies/integration/risk: depends only on `arena.h` and intrusive-list node base. Integration role is deliberately minimal: it decouples thread-dispatcher list management from full arena internals. Risk is low; main invariant is that the referenced arena outlives the client node.
