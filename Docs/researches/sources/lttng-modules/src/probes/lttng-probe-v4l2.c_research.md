# Research: sources/lttng-modules/src/probes/lttng-probe-v4l2.c

Source group: `group-007309-ade8bfdb22c1`
Grouped report: `Docs/researches/groups/group-007309-ade8bfdb22c1_research.md`

## `sources/lttng-modules/src/probes/lttng-probe-v4l2.c`
V4L2 tracepoint probe wrapper.

Dependencies and integration:
Built when `CONFIG_VIDEO_V4L2` is enabled. Includes media internal headers needed by the kernel trace event declarations.

Risks/study notes:
Like FS probes, it can depend on media header layout beyond generic exported headers.
