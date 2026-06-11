# Research: sources/lttng-modules/src/Kbuild

Source group: `group-007305-9be76163890a`
Grouped report: `Docs/researches/groups/group-007305-9be76163890a_research.md`

## `sources/lttng-modules/src/Kbuild`
Purpose: main kernel build manifest for LTTng modules and in-tree objects. Important configuration: rejects kernels with stale duplicate `version.h`, includes `src/Kbuild.common`, sets include path, enumerates all major modules (`lttng-tracer`, wrappers, ring buffer clients, counters, probes, tests), and conditionally adds objects based on kernel config such as syscall tracepoints, perf, namespace support, probes, and preemption mode. Dependencies/integration: central integration point between Kconfig selections and object composition. Risks/study notes: many conditional object additions encode feature matrix assumptions; breakage often appears here first when kernel config or file lists drift.
