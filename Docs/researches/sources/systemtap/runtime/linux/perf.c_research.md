# Research: sources/systemtap/runtime/linux/perf.c

Source group: `group-007656-e7595c318bd7`
Grouped report: `Docs/researches/groups/group-007656-e7595c318bd7_research.md`

## `sources/systemtap/runtime/linux/perf.c`
Purpose: initializes, tears down, and reads perf-based probes/counters. Key symbols/deps: `_stp_perf_init`, `_stp_perf_del`, `_stp_perf_init_n`, `_stp_perf_read_init`, `_stp_perf_read`, `struct stap_perf_probe`, `perf_event_create_kernel_counter`, percpu event arrays for system-wide mode, per-thread event for task mode, workqueue path for privileged system-wide registration. Integration/risk/study: runtime backend for perf probes; notable risks are capability-sensitive initialization, architecture/kernel-specific unsupported errors normalized to warnings, and separate life cycles for system-wide versus per-thread counters.
