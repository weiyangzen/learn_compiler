# Research: sources/lttng-modules/include/ringbuffer/nohz.h

Source group: `group-007304-952e099d24af`
Grouped report: `Docs/researches/groups/group-007304-952e099d24af_research.md`

## `sources/lttng-modules/include/ringbuffer/nohz.h`
Small feature-gated API for NOHZ tick interactions. If `CONFIG_LIB_RING_BUFFER` is enabled it exposes real flush/stop/restart hooks; otherwise it compiles to no-ops.
This is a narrow integration seam for quiescent-state and timer behavior. Risk is low here; behavior depends entirely on unseen implementation and config.
