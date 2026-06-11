# Research: sources/lttng-modules/include/lttng/abi.h

Source group: `group-007303-6761360bc27f`
Grouped report: `Docs/researches/groups/group-007303-6761360bc27f_research.md`

## `sources/lttng-modules/include/lttng/abi.h`
- Main kernel/userspace ABI header. It defines the current ABI version (`major 2`, `minor 7`), ioctl numbers, packed control structures, and enum values shared with userspace tools.
- Core configuration structures are `lttng_kernel_abi_channel`, `..._event`, `..._event_notifier`, `..._context`, `..._filter_bytecode`, tracker args, and the counter-family structs. Many newer structs carry explicit `len` fields or pointer-sized `uint64_t` members for extensibility.
- Important enums model instrumentation kinds, syscall entry/exit and ABI selection, event match policy, session output format, context types, tracker types, and counter schema. `lttng_kernel_abi_event` also carries a user token and an `event_ext` pointer for opt-in extensions.
- Counter support is noticeably more modern than in `abi-old.h`: dimensions, keys, actions, descriptor queries, and optional experimental read/aggregate/clear operations are all represented explicitly.
- Ioctl numbering is carefully partitioned and annotated with reservations for old ABI ranges. The header also keeps “wrong direction but compatible” legacy aliases such as `LTTNG_KERNEL_ABI_OLD_SESSION_SET_NAME`.
- Risks/study notes: this file is ABI-critical. Packed layout, explicit integer widths, and ioctl number stability are non-negotiable. Study it together with `abi-old.h` to understand what changed and why backward-compatible shims still exist.
