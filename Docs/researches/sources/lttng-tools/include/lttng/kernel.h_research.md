# Research: sources/lttng-tools/include/lttng/kernel.h

Source group: `group-007312-6699c63e4480`
Grouped report: `Docs/researches/groups/group-007312-6699c63e4480_research.md`

## `sources/lttng-tools/include/lttng/kernel.h`
Small public enum-only header describing kernel tracer readiness/error states. `enum lttng_kernel_tracer_status` maps session-daemon/kernel-module failures into stable API values used by `lttng_get_kernel_tracer_status()`. Its integration role is diagnostic/reporting rather than behavior control. Risk is semantic drift if daemon-side failure modes change without updating this public status taxonomy.
