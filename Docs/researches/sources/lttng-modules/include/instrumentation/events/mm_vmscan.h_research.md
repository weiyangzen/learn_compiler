# Research: sources/lttng-modules/include/instrumentation/events/mm_vmscan.h

Source group: `group-007296-d691c34559c4`
Grouped report: `Docs/researches/groups/group-007296-d691c34559c4_research.md`

## `sources/lttng-modules/include/instrumentation/events/mm_vmscan.h`
- Purpose: MM reclaim/vmscan tracepoints for kswapd wake/sleep, direct reclaim, slab shrinkers, LRU isolation, writeback, and inactive-LRU shrink behavior.
- Important symbols/configuration: Local reclaim flag macros and helpers (`trace_reclaim_flags`, `trace_shrink_flags`) abstract kernel MM API differences; many event classes are version-split around `reclaim_stat`, `classzone_idx`, `isolate_mode_t`, and writepage inputs.
- Dependencies/integration: Requires core MM headers, memcg, and `mm_inline.h` on newer kernels; mirrors changing reclaim APIs and statistics layout across kernel generations.
- Risks/study notes: Semantics are easy to misread because older branches reconstruct flags while newer ones infer them from page/file state; study by kernel epoch, especially around 4.5, 5.2, and 6.7 transitions.
