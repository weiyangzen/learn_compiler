# Research: sources/lttng-tools/src/bin/lttng-sessiond/modules-map-group.cpp

Source group: `group-007320-fc6f6e1cc371`
Grouped report: `Docs/researches/groups/group-007320-fc6f6e1cc371_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/modules-map-group.cpp`
- Purpose: kernel-side implementation of a map/counter group abstraction backed by lttng-modules counter ioctls.
- Important helpers: `make_single_dimension_index()` builds a 1-D kernel counter index; `from_counter_value()` converts tracer values into `sessiond::map::element_value`; `bitness_from_value_type()` and `to_tracer_coalesce_hits()` translate config-layer enum choices into kernel ABI values; `make_counter_conf()` assembles `lttng_kernel_abi_counter_conf`.
- Core operations: `read_element()` performs per-index/per-cpu reads via `kernctl_counter_read`; `aggregate_element()` reads aggregated values across CPUs; `clear_element()` resets one element. All convert `EOVERFLOW` into “index out of range” and special-case `EINVAL` for invalid CPU selection.
- Creation path: `create_for_event_notifier_group()` issues `kernctl_create_event_notifier_group_error_counter()`, sets `FD_CLOEXEC`, and returns a `map_group` owning the resulting fd. This is clearly wired for event-notifier error accounting, not general map channels.
- Unimplemented path: `create_for_session()` currently throws unsupported, so session-scoped kernel map channels are intentionally not present yet.
- Dependencies: kernel counter ABI types from `<common/lttng-kernel.hpp>` and ioctl wrappers from `<common/kernel-ctl/kernel-ctl.hpp>`; config input comes from `map_channel_configuration`.
- Risks: only 1-D counters are supported in visible code; `SIGNED_INT_MAX` chooses 32/64-bit width from host pointer size, so ABI meaning depends on build architecture; `EINVAL` from reads is treated as invalid CPU even though the comment notes it can also indicate local programming errors.
- Study notes: this file is narrow but important for notifier error accounting. Follow how `coalesce_hits` is derived from `update_policy` because that changes whether updates count per event or per rule match.
