# Research: sources/lttng-modules/src/probes/lttng-probe-writeback.c

Source group: `group-007309-ade8bfdb22c1`
Grouped report: `Docs/researches/groups/group-007309-ade8bfdb22c1_research.md`

## `sources/lttng-modules/src/probes/lttng-probe-writeback.c`
Writeback tracepoint probe wrapper with one compatibility shim.

Important symbols:
`#define global_dirty_limit wrapper_global_dirty_limit()` redirects instrumentation references to an LTTng wrapper because kernel export/visibility changed.

Dependencies and integration:
Built only when `CONFIG_KALLSYMS_ALL` is enabled per `Kbuild`. Includes `wrapper/writeback.h` and kernel `trace/events/writeback.h`.

Risks/study notes:
This probe relies on nontrivial compatibility plumbing; lack of `CONFIG_KALLSYMS_ALL` disables it entirely.
