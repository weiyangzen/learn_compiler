# Research: sources/lttng-tools/include/lttng/kernel-probe.h

Source group: `group-007312-6699c63e4480`
Grouped report: `Docs/researches/groups/group-007312-6699c63e4480_research.md`

## `sources/lttng-tools/include/lttng/kernel-probe.h`
Public C API for opaque kernel kprobe locations used by liblttng-ctl. Important symbols are the opaque `lttng_kernel_probe_location`, the type/status enums, and the two constructors for symbol+offset and absolute address forms; getters enforce type-specific preconditions. It depends only on fixed-width integers and `LTTNG_EXPORT`, so this is ABI-facing surface area for kernel event-rule configuration. Main risk is misuse of typed getters on the wrong location variant; study it alongside the kernel kprobe event-rule APIs that consume these objects.
