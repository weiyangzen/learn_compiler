# Research: sources/lttng-modules/include/ringbuffer/api.h

Source group: `group-007304-952e099d24af`
Grouped report: `Docs/researches/groups/group-007304-952e099d24af_research.md`

## `sources/lttng-modules/include/ringbuffer/api.h`
Umbrella include for the ring-buffer public API. It combines backend, frontend, VFS, and the fast-path frontend API into one client-facing header.
Its main significance is build layering: comments note that `frontend_api.h` depends on client static inlines, so clients should include this composite header rather than piecing it together arbitrarily. No logic lives here.
