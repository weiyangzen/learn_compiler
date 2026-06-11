# Research: sources/systemtap/tapset-perfmon.cxx

Source group: `group-007666-d3813a0641ab`
Grouped report: `Docs/researches/groups/group-007666-d3813a0641ab_research.md`

## `sources/systemtap/tapset-perfmon.cxx`
- Purpose: implements `perf` probes using kernel perf events, supporting system-wide sampling, process-bound sampling, and named counters.
- Important symbols/config:
  - Syntax pieces: `type`, `config`, optional `sample`, `hz`, `process`, `counter`.
  - `perf_derived_probe` rewrites its location components into a canonical perf probe point.
  - `perf_builder::build()` enforces kernel prerequisites (`perf_event_create_kernel_counter`, `CONFIG_PERF_EVENTS`), validates sampling period/frequency, disallows wildcards in counter names, and tracks duplicate counters in `sess.perf_counters`.
- Dependencies:
  - Perf runtime helpers in emitted `linux/perf.h` / `linux/perf.c`.
  - Task-finder integration for process-tagged probes without explicit counters.
  - Kernel `perf_event.h`.
- Integration role:
  - Generated `stap_perf_probe` array holds `perf_event_attr`, callback pointer, probe metadata, and optional task-finder target descriptors.
  - `handle_perf_probe()` maps perf callbacks into generic probe context, setting `c->uregs` or `c->kregs` based on `user_mode(regs)`.
  - `sort_for_bpf()` serializes a concise backend key string for BPF ordering/deduping.
- Risks:
  - Counter probes mutate the original probe body by prepending `next`, relying on later dead-code cleanup to warn if meaningful code follows.
  - Process resolution via `find_executable()` and task-finder behavior can make semantics depend on runtime task discovery.
  - Sampling defaults (`1000000`) are hardcoded.
- Study notes:
  - Distinguish three modes: system-wide, process-tagged sampling, and named perf counters.
  - The generated array layout is the core ABI between translator output and perf runtime helpers.
