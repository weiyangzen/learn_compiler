# Research: sources/perfetto/src/trace_processor/importers/proto/system_probes_parser.cc

Source group: `group-007516-078a7a293bcb`
Grouped report: `Docs/researches/groups/group-007516-078a7a293bcb_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/system_probes_parser.cc`
Large parser for Linux/Android system-probe payloads, responsible for metadata population, process/thread tree updates, process-memory/runtime counters, fd snapshots, sysstat counters, disk/PSI/thermal/cpuidle/slab metrics, and CPU/GPU/interrupt inventory tables. Important helpers are version/fingerprint parsing, keyed name mappers (`GetPsiResourceKey`, `GetProcessMemoryKey`, `GetSmapsKey`), cluster derivation from CPU capacities/frequencies, and per-device delta state in `disk_state_map_`; dependencies span most core trackers (`ProcessTracker`, `TrackTracker`, `EventTracker`, `ClockTracker`, `MachineTracker`, `GpuTracker`, `CpuTracker`, metadata/stats/storage tables). Main risks are heuristic behavior and backward-compatibility fallbacks: hardcoded Android version mapping only for older releases, kworker/cmdline rewriting heuristics, first-sample disk counters producing no output, defaulting page size to 4096, and unknown/unsupported fields generally incrementing stats instead of failing.
