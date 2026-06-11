# Research: sources/perfetto/src/trace_processor/importers/generic_kernel/generic_kernel_parser.cc

Source group: `group-007510-471c5882fad0`
Grouped report: `Docs/researches/groups/group-007510-471c5882fad0_research.md`

## `sources/perfetto/src/trace_processor/importers/generic_kernel/generic_kernel_parser.cc`
- Purpose: parses generic kernel proto events for task states, task rename, process tree, CPU frequency, and GPU frequency.
- Important symbols: pending-state helpers, constructor-interned task-state strings, `ParseGenericTaskStateEvent`, `GetUtidForState`, `PushSchedSwitch`, `ParseGenericProcessTree`, `ParseGenericCpuFrequencyEvent`, `ParseGenericGpuFrequencyEvent`.
- Dependencies: process/sched/thread-state/gpu/track/event/stats trackers, generic kernel pbzero decoders, storage/context.
- Integration role: semantic backend for platform-neutral kernel scheduling/process/frequency data in trace packets.
- Risks: context-switch reconstruction is asynchronous and timestamp-sensitive; `PushSchedSwitch` only patches hanging end-state if close timestamp exactly matches, so out-of-order or coarse timestamps can lose end-state fidelity; invalid state ordering increments stats and drops events.
- Study notes: task creation/destruction is modeled explicitly via `ProcessTracker::StartNewThread/EndThread`; CPU frequency is stored as counter in kHz derived from Hz/1000.
