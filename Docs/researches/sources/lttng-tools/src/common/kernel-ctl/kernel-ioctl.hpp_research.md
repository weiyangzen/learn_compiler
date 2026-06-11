# Research: sources/lttng-tools/src/common/kernel-ctl/kernel-ioctl.hpp

Source group: `group-007333-bbcfb048ce0f`
Grouped report: `Docs/researches/groups/group-007333-bbcfb048ce0f_research.md`

## `sources/lttng-tools/src/common/kernel-ctl/kernel-ioctl.hpp`
- Purpose: defines the numeric ioctl ABI shared with the kernel tracer, including old and current variants.
- Important symbols/config: kernel ABI version macros, ring-buffer ioctl numbers, session/channel/event/tracker/counter/event-notifier ioctls, and intentionally preserved “wrong direction” legacy ioctls for compatibility.
- Dependencies/integration/risks: this is ABI-critical binary tooling material. Study note: the file itself documents duplicated numbers and backward-compat quirks; any change here is compatibility-sensitive across kernel and userspace.
