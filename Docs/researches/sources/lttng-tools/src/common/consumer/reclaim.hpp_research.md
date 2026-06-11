# Research: sources/lttng-tools/src/common/consumer/reclaim.hpp

Source group: `group-007330-1eec9fcb0da0`
Grouped report: `Docs/researches/groups/group-007330-1eec9fcb0da0_research.md`

## `sources/lttng-tools/src/common/consumer/reclaim.hpp`
- Defines the tiny result struct returned by memory reclamation operations.
- Important symbols:
  - `lttng::consumer::memory_reclaim_result` with `subbuffers_reclaimed` and `pending_subbuffers_to_reclaim`.
- Dependencies: only `<cstdint>`.
- Integration role:
  - Shared value type used by reclaim code and timer tasks to report immediate vs deferred reclaim progress.
- Risks:
  - No semantic metadata beyond field names; callers must interpret counts consistently.
- Study notes:
  - This is intentionally minimal and ABI-friendly.
