# Research: sources/lttng-tools/src/common/kernel-ctl/kernel-ctl.hpp

Source group: `group-007333-bbcfb048ce0f`
Grouped report: `Docs/researches/groups/group-007333-bbcfb048ce0f_research.md`

## `sources/lttng-tools/src/common/kernel-ctl/kernel-ctl.hpp`
- Purpose: declares the kernel control wrapper API used by the rest of the daemon/consumer stack.
- Important symbols/config: prototypes span session lifecycle, event creation, tracker control, filter/capture upload, ring-buffer operations, snapshots, metadata, and index field extraction.
- Dependencies/integration/risks: callers rely on this typed façade rather than raw ioctls. The header also documents syscall-mask allocation semantics.
