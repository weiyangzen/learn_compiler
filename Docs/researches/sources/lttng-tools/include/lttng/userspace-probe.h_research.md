# Research: sources/lttng-tools/include/lttng/userspace-probe.h

Source group: `group-007312-6699c63e4480`
Grouped report: `Docs/researches/groups/group-007312-6699c63e4480_research.md`

## `sources/lttng-tools/include/lttng/userspace-probe.h`
Public API for opaque userspace probe lookup methods and locations. It supports ELF function probes and SDT/USDT tracepoints, exposes typed constructors/getters, and makes binary FDs observable so callers can understand lifetime pinning; it also exposes function instrumentation type, currently only entry instrumentation. Integration role is user-space instrumentation configuration for event rules. Risks are strict type/precondition requirements and dependence on external binary/ELF/SDT semantics.
