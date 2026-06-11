# Research: sources/lttng-tools/src/common/kernel-ctl/kernel-ctl.cpp

Source group: `group-007333-bbcfb048ce0f`
Grouped report: `Docs/researches/groups/group-007333-bbcfb048ce0f_research.md`

## `sources/lttng-tools/src/common/kernel-ctl/kernel-ctl.cpp`
- Purpose: wraps LTTng kernel tracer ioctls behind typed helper functions and handles compatibility between old and new kernel ABIs.
- Important symbols/config: `LTTNG_IOCTL_CHECK`, `LTTNG_IOCTL_NO_CHECK`, lazy global `lttng_kernel_abi_use_old_abi`, `compat_ioctl_no_arg`, and a large family of `kernctl_*` helpers for sessions, channels, events, filters, trackers, counters, ring buffers, and metadata.
- Dependencies/integration/risks: sits directly atop `ioctl` numbers from `kernel-ioctl.hpp` and ABI structs from kernel headers. Integration role is the sole user-space/kernel boundary wrapper in this subset. Study note: compatibility decisions are stateful and process-global; once old/new ABI is inferred, later calls follow that branch.
