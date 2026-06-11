# Research: sources/lttng-modules/include/lttng/cpuhotplug.h

Source group: `group-007303-6761360bc27f`
Grouped report: `Docs/researches/groups/group-007303-6761360bc27f_research.md`

## `sources/lttng-modules/include/lttng/cpuhotplug.h`
- Declares LTTng CPU hotplug integration points, but only for kernels `>= 4.10.0`.
- `enum lttng_cpuhp_component` tags registered callbacks by subsystem area: ring buffer frontend/backend/iterator and perf-counter contexts. `struct lttng_cpuhp_node` embeds a component tag plus an `hlist_node`.
- Exposes hotplug state variables (`lttng_hp_prepare`, `lttng_hp_online`, plus ring-buffer copies) and callback prototypes for backend prepare, frontend online/offline/dead, iterator online, and ring-buffer state setters.
- Integration role is coordinating per-cpu data structures with kernel CPU online/offline transitions, especially ring buffers and perf events.
- Risks/study notes: all declarations disappear on older kernels, so callers must be version-aware. This header is mostly glue code and state-sharing rather than standalone logic.
