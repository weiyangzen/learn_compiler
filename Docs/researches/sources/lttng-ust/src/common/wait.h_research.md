# Research: sources/lttng-ust/src/common/wait.h

Source group: `group-007371-602a8cac89d3`
Grouped report: `Docs/researches/groups/group-007371-602a8cac89d3_research.md`

## `sources/lttng-ust/src/common/wait.h`
- Purpose: tiny polling-based timeout wait macro.
- Important symbols: `wait_cond_interruptible_timeout`.
- Dependencies/configuration: uses `poll(NULL, 0, 10)` loops and expects `errno`/`ETIMEDOUT`.
- Integration role: generic internal wait primitive for condition polling without more elaborate synchronization machinery.
- Risks: macro evaluates `_cond` repeatedly; fixed 10 ms granularity trades latency for simplicity; requires surrounding includes/environment for `errno`.
- Study notes: this is intentionally simple and coarse, suitable for control-plane waits rather than high-performance data paths.
