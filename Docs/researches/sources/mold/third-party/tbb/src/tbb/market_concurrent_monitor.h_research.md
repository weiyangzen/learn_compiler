# Research: sources/mold/third-party/tbb/src/tbb/market_concurrent_monitor.h

Source group: `group-007406-4a70ca9b1164`
Grouped report: `Docs/researches/groups/group-007406-4a70ca9b1164_research.md`

## `sources/mold/third-party/tbb/src/tbb/market_concurrent_monitor.h`
- Purpose: monitor specialization for market/arena coordination, including resumable-task support.
- Important symbols: `market_context`, `resume_node` under `__TBB_RESUMABLE_TASKS`, `market_concurrent_monitor`.
- Dependencies: `concurrent_monitor.h`, `scheduler_common.h`, atomics.
- Integration role: extends generic monitor wait contexts with `(uniq_addr, arena*)` metadata so higher layers can target wakeups.
- Special behavior: `resume_node::notify()` is intentionally two-phase and only resumes after two notifications, one from the monitor and one from post-resume stack-switch logic.
- Risks: resumable-task path is timing-sensitive; destructor spin-waits for delayed notify completion if a wakeup was skipped.
