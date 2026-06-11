# Research: sources/lttng-ust/src/lib/lttng-ust/perf_event.h

Source group: `group-007376-c307a187d43b`
Grouped report: `Docs/researches/groups/group-007376-c307a187d43b_research.md`

## `sources/lttng-ust/src/lib/lttng-ust/perf_event.h`
Purpose: vendored Linux perf UAPI header copied from kernel v4.7, exposing perf event enums, structs, ioctls, mmap page layout, record formats, and sampling metadata. Important symbols: `perf_event_attr`, `perf_event_mmap_page`, `perf_event_type`, `perf_branch_entry`, `PERF_EVENT_IOC_*`; deps are kernel-style headers (`linux/types.h`, `linux/ioctl.h`, `asm/byteorder.h`). Integration role: local ABI definition for code that needs perf-compatible structure/layout without relying on host headers; risk/study note: this is a frozen kernel snapshot, so compatibility depends on consumers tolerating missing newer perf ABI fields.
