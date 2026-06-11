# Research: sources/perfetto/src/traced/probes/ftrace/compact_sched.h

Source group: `group-007546-cfafac1dc6e8`
Grouped report: `Docs/researches/groups/group-007546-cfafac1dc6e8_research.md`

## `sources/perfetto/src/traced/probes/ftrace/compact_sched.h`
Declares the compact sched format descriptors, config helpers, per-event packed buffers, comm interner, and batch buffer. Important constants are `CommInterner::kExpectedCommLength = 16` and `kMaxElements = 4096`, reflecting kernel task comm expectations and an intentionally fixed-capacity interning strategy. Study note: `CompactSchedConfig` only carries a boolean, so all runtime safety hangs off prior format validation.
