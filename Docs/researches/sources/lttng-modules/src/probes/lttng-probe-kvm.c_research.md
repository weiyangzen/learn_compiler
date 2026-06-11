# Research: sources/lttng-modules/src/probes/lttng-probe-kvm.c

Source group: `group-007309-ade8bfdb22c1`
Grouped report: `Docs/researches/groups/group-007309-ade8bfdb22c1_research.md`

## `sources/lttng-modules/src/probes/lttng-probe-kvm.c`
Generic KVM probe module. Thin wrapper around kernel `trace/events/kvm.h`.

Dependencies and integration:
Built when `CONFIG_KVM` is enabled.

Risks/study notes:
Base KVM probe is simpler than x86-specialized modules, but still bound to kernel tracepoint schema.
