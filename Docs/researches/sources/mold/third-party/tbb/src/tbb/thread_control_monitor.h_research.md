# Research: sources/mold/third-party/tbb/src/tbb/thread_control_monitor.h

Source group: `group-007407-26a2771110fc`
Grouped report: `Docs/researches/groups/group-007407-26a2771110fc_research.md`

## `sources/mold/third-party/tbb/src/tbb/thread_control_monitor.h`
- Purpose: specialized concurrent monitor context types for parking/waking threads waiting on market/arena events, including resumable-task aware resume nodes.
- Important symbols/config: `market_context` tags waiters by unique address plus arena; `resume_node` extends `wait_node<market_context>` and coordinates a two-notify handshake before calling `resume`; `thread_control_monitor` aliases `thread_context` to `sleep_node` and `resume_context` to `resume_node`.
- Dependencies/integration/risk: depends on `concurrent_monitor.h` and scheduler types. Integration role is wait-list infrastructure used by arenas/dispatchers and resumable tasks. Risk: `resume_node::notify` relies on exactly two notifications from different sources; destructor spins if a skipped wakeup is pending, which can expose ordering bugs.
