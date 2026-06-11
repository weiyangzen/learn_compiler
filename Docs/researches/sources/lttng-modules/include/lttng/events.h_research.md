# Research: sources/lttng-modules/include/lttng/events.h

Source group: `group-007304-952e099d24af`
Grouped report: `Docs/researches/groups/group-007304-952e099d24af_research.md`

## `sources/lttng-modules/include/lttng/events.h`
Core public type/model header for LTTng kernel events, channels, sessions, and probe descriptors. It defines the metadata type system (`lttng_kernel_type_*`, `lttng_kernel_enum_desc`, `lttng_kernel_event_field`), event/channel polymorphic roots (`lttng_kernel_event_common`, `lttng_kernel_channel_common`), session trackers, and static-construction macros used by generated tracepoint code.
Important symbols are the compound-literal macros (`lttng_kernel_static_type_*`, `lttng_kernel_static_event_field`, enum entry helpers), per-CPU `lttng_dynamic_len_stack`, and `lttng_kernel_get_chan_common_from_event_common()` which dispatches event kinds to channel parents. Dependencies are broad: kernel list/kprobe/uprobe APIs plus LTTng ABI, tracer, endian, and version headers. Main risks are macro-heavy static initialization, subtle signedness/endian flags, and private-pointer based object layouts that must stay consistent with unseen implementations.
