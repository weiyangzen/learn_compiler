# Research: sources/lttng-tools/src/bin/lttng/uprobe.hpp

Source group: `group-007327-2d0f7f34e901`
Grouped report: `Docs/researches/groups/group-007327-2d0f7f34e901_research.md`

## `sources/lttng-tools/src/bin/lttng/uprobe.hpp`
- Declares the userspace-probe parser entry point and forward-declares `lttng_userspace_probe_location`.
- The main exported symbol is `parse_userspace_probe_opts()`.
- Integration role is a narrow helper interface for command-side event/probe configuration. ABI note: ownership of the returned probe-location object is transferred to the caller.
