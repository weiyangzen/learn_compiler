# Research: sources/lttng-tools/src/bin/lttng-sessiond/kernel.cpp

Source group: `group-007319-791670c897c6`
Grouped report: `Docs/researches/groups/group-007319-791670c897c6_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/kernel.cpp`
- Purpose: implements kernel-tracer sessiond support: ABI object construction, tracer initialization/cleanup, event notifier management, syscall/probe helpers, and version/feature checks.
- Important symbols: `make_kernel_abi_channel()` maps channel config to `lttng_kernel_abi_channel`; `lsm::make_kernel_abi_event_from_event_rule()` translates kernel event rules into kernel ABI events; `allocate_next_kernel_stream_group_key()` issues monotonically increasing channel keys; `init_kernel_tracer()` loads modules, opens `/proc/lttng`, validates versions, sets up event notifier infrastructure and syscall table; `kernel_register_event_notifier()`/`kernel_unregister_event_notifier()` manage trigger-backed notifier rules.
- Dependencies/configuration: heavy dependence on `kernctl_*` ioctls, LTTng event-rule/condition APIs, module loading (`modprobe_*`), notification thread commands, error accounting, UST userspace-probe lookup helpers, URCU hash tables, and global state in `lttng-sessiond.hpp`.
- Integration role: this is the kernel-domain control core used during startup, channel/event creation, trigger registration, feature gating, and teardown.
- Risks/study notes: many invalid states throw exceptions or abort; kernel notifier support is “soft-fail” at some points and fatal at others; several globals (`kernel_tracer_fd`, notifier fds, hash table, status) create a state machine that callers must respect. Probe offset sanitization is architecture-specific and only handles ARM/AArch64 low-bit clearing in this subset.
