# Research: sources/lttng-modules/include/instrumentation/events/lttng-statedump.h

Source group: `group-007296-d691c34559c4`
Grouped report: `Docs/researches/groups/group-007296-d691c34559c4_research.md`

## `sources/lttng-modules/include/instrumentation/events/lttng-statedump.h`
- Purpose: Declares the structured state-dump events LTTng uses to snapshot processes, namespaces, files, VM maps, network interfaces, block devices, interrupts, and x86 CPU topology.
- Important symbols/configuration: Event families are prefixed `lttng_statedump_*`; namespace events are selectively present by kernel version/header availability, and CPU topology fields switch from legacy `phys_proc_id/cpu_core_id` to `topo.pkg_id/core_id` on newer x86 kernels.
- Dependencies/integration: Pulls in broad kernel namespace and task headers plus optional `fs/mount.h`; these events are session-oriented and all take `struct lttng_kernel_session *session`.
- Risks/study notes: This file is integration-heavy rather than algorithmic; risks are mostly compile-time header/layout drift and runtime sensitivity around dereferencing task/namespace state under RCU.
