# Research: sources/perfetto/src/profiling/perf/event_config.cc

Source group: `group-007490-2d67b135d585`
Grouped report: `Docs/researches/groups/group-007490-2d67b135d585_research.md`

## `sources/perfetto/src/profiling/perf/event_config.cc`
- Purpose: parses `PerfEventConfig` protobufs into validated `perf_event_attr` setups plus higher-level metadata describing how sampling/polling should run.
- Important symbols/config: defaults for frequency/ring-buffer pages/read tick/descriptor timeout/unwind-state clearing, helpers `ParseTracepointAndResolveId`, `ReadPmuTypeFromSysfs`, `ParseTargetFilter`, `ChooseActualRingBufferPages`, `ToPerfCounter`, `ToClockId`, `WithEventModifiers`, `MakePerfCounter`, and `EventConfig::{Create,CreatePolling,CreateSampling}`.
- Dependencies/integration: depends on generated perf protos, `perf_event.h`, tracepoint-id lookup callback, page-size helpers, and `regs_parsing`; this is the normalization boundary from trace config to kernel syscall parameters.
- Risks/study notes: supports both legacy and newer config shapes; rejects invalid raw-event specifications and unsupported unwind modes; sample-type construction carefully distinguishes normal user unwinding from `UNWIND_KERNEL_FRAME_POINTER`, where the kernel walks userspace frame pointers and userspace stack/regs capture is disabled.
