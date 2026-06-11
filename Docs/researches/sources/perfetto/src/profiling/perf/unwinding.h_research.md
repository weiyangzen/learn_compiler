# Research: sources/perfetto/src/profiling/perf/unwinding.h

Source group: `group-007491-2189d9346ef3`
Grouped report: `Docs/researches/groups/group-007491-2189d9346ef3_research.md`

## `sources/perfetto/src/profiling/perf/unwinding.h`
Declares the unwinder subsystem and its ownership wrapper. `Unwinder` encapsulates per-data-source/per-process unwinding state, shared queue access, and callbacks to the producer; `UnwinderHandle` guarantees construction/destruction on the dedicated task thread and exposes `operator->()` for posting work. Important configuration includes `kUnwindQueueCapacity = 1024` and the `UnwindMode` enum distinguishing unwindstack, userspace FP, and kernel FP modes. Study note: comments here explain why out-of-order sample processing is allowed and why unwinding is isolated from the main producer thread.
