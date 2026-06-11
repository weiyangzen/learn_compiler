# Research: sources/lttng-tools/src/bin/lttng-sessiond/trace-kernel.hpp

Source group: `group-007322-45801937d585`
Grouped report: `Docs/researches/groups/group-007322-45801937d585_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/trace-kernel.hpp`
Declares `ltt_kernel_event_notifier_rule`, which bundles kernel fd, token, error-counter index, trigger/filter pointers, optional userspace probe location, LFHT node, and RCU head. Integration role: data structure shared by kernel notifier management code. Study note: comments still mention linked-list removal even though the visible structure uses LFHT/RCU, so older terminology remains.
