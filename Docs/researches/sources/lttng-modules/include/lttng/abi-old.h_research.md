# Research: sources/lttng-modules/include/lttng/abi-old.h

Source group: `group-007303-6761360bc27f`
Grouped report: `Docs/researches/groups/group-007303-6761360bc27f_research.md`

## `sources/lttng-modules/include/lttng/abi-old.h`
- Defines the pre-2.14 style kernel/userspace ABI structures and ioctl numbers kept for backward compatibility; the file comment calls out that it lacks compat 32/64-bit support.
- Old structs such as `lttng_kernel_abi_old_channel`, `..._old_event`, `..._old_context`, and the old counter structs use fixed padding blocks to preserve layout expectations across versions.
- It includes `<linux/fs.h>` and `<lttng/abi.h>`, so the old ABI is explicitly layered beside the current ABI rather than fully separate.
- Ioctl numbers occupy the older reserved ranges (`0x40`..`0x44`, `0x50`..`0x53`, `0x60`..`0x61`, `0x70`, `0x80`..`0x84`, `0xC0`..`0xC2`), matching the reservation comments in `abi.h`.
- Counter support here uses fixed-size packed arrays (`LTTNG_KERNEL_ABI_OLD_COUNTER_DIMENSION_MAX == 4`) instead of the newer pointer-and-length style descriptors.
- Risks/study notes: layout compatibility is the whole point, so padding and `__attribute__((packed))` matter as much as field meaning. When comparing old vs current ABI, watch field reordering, added length fields, and ioctl number reservations.
