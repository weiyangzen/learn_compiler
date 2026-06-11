# Research: sources/systemtap/runtime/linux/map_runtime.h

Source group: `group-007656-e7595c318bd7`
Grouped report: `Docs/researches/groups/group-007656-e7595c318bd7_research.md`

## `sources/systemtap/runtime/linux/map_runtime.h`
Purpose: implements per-CPU and aggregate map allocation/destruction/initialization. Key symbols/deps: `struct pmap`, `_stp_map_new`, `_stp_pmap_new`, `_stp_map_init`, `_stp_map_del`, `_stp_pmap_del`, percpu accessors using `per_cpu_ptr`, node pools and hash buckets initialized with list wrappers. Integration/risk/study: core aggregation/map storage backend; important risks are CPU hotplug assumptions, large preallocation behavior, and failure cleanup across per-CPU allocations.
