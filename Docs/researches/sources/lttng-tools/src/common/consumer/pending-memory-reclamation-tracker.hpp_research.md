# Research: sources/lttng-tools/src/common/consumer/pending-memory-reclamation-tracker.hpp

Source group: `group-007330-1eec9fcb0da0`
Grouped report: `Docs/researches/groups/group-007330-1eec9fcb0da0_research.md`

## `sources/lttng-tools/src/common/consumer/pending-memory-reclamation-tracker.hpp`
- Declares the tracker class for pending multi-stream memory reclamation operations.
- Important symbols/configuration:
  - Internal `_pending_stream_counts` map from request token to outstanding stream count.
  - Setters for `_error_socket` and `_scheduler`.
  - Public methods: `register_stream`, `stream_completed`, `complete_if_no_pending_streams`.
- Dependencies: scheduler, optional forward declarations, mutex/unordered_map.
- Integration role:
  - Shared coordination utility used by reclaim-related consumer code.
- Risks:
  - Class guarantees are purely runtime/documentation-based; misuse before `set_error_socket()`/`set_scheduler()` will fail late.
- Study notes:
  - Header docs clearly describe the intended lifecycle of explicit reclaim requests.
