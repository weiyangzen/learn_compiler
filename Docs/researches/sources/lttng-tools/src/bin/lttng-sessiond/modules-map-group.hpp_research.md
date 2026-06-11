# Research: sources/lttng-tools/src/bin/lttng-sessiond/modules-map-group.hpp

Source group: `group-007320-fc6f6e1cc371`
Grouped report: `Docs/researches/groups/group-007320-fc6f6e1cc371_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/modules-map-group.hpp`
- Purpose: declares the kernel implementation of `sessiond::map::group`, specialized for tracers that expose only one visible counter fd and no per-CPU handle object.
- Important symbols: `kernel_map_handle` is a dummy type used only to satisfy the shared template shape with UST; `map_group` owns `_tracer_counter_fd` and a referenced `map_channel_configuration`.
- Public API: `read_element`, `aggregate_element`, and `clear_element` provide the runtime access surface; `create_for_event_notifier_group()` and `create_for_session()` are the factory entry points.
- Integration role: acts as the kernel-domain bridge between generic map abstractions and concrete lttng-modules counter ioctls. The header comment explicitly ties one creation path to event-notifier error accounting.
- Ownership model: move-only, non-copyable, with config held by reference rather than copied, consistent with the orchestrator/config identity pattern elsewhere in this subset.
- Risks: the header advertises session-scoped creation even though the implementation throws unsupported, so callers must tolerate a partially implemented feature surface; lifetime correctness again depends on the referenced config object outliving the map group.
- Study notes: read alongside `modules-map-group.cpp`; the header tells you the intended product shape, while the `.cpp` shows only the notifier-attached counter path is real today.
