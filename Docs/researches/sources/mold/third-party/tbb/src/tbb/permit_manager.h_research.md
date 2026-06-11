# Research: sources/mold/third-party/tbb/src/tbb/permit_manager.h

Source group: `group-007406-4a70ca9b1164`
Grouped report: `Docs/researches/groups/group-007406-4a70ca9b1164_research.md`

## `sources/mold/third-party/tbb/src/tbb/permit_manager.h`
- Purpose: abstract interface for worker-permit allocation and thread-request observation.
- Important symbols: `permit_manager`, `create_client`, `register_client`, `unregister_and_destroy_client`, `set_active_num_workers`, `adjust_demand`, `set_thread_request_observer`.
- Dependencies: `oneapi/tbb/info.h`, `_utils.h`, `thread_request_serializer.h`.
- Integration role: decouples arena demand accounting from the concrete market/private implementation that manages worker supply.
- Risks: `notify_thread_request` asserts that an observer was registered first; interface assumes implementations handle all synchronization.
