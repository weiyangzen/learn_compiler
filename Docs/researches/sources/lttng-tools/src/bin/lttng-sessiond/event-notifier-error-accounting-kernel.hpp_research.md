# Research: sources/lttng-tools/src/bin/lttng-sessiond/event-notifier-error-accounting-kernel.hpp

Source group: `group-007318-449f24e3619d`
Grouped report: `Docs/researches/groups/group-007318-449f24e3619d_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/event-notifier-error-accounting-kernel.hpp`
- Purpose: declares the kernel backend API for notifier error accounting.
- Important symbols: `init`, `fini`, `register_kernel_event_notifier_group`, `register_event_notifier`, `unregister_event_notifier`, `get_event_notifier_error_count`.
- Dependencies: shared `event-notifier-error-accounting.hpp` and trigger type declarations.
- Integration role: namespace-level backend surface mirrored by the UST backend and consumed by the common dispatcher.
- Risks: comments imply strict domain routing assumptions; header alone does not expose singleton/global nature.
- Study notes: useful for understanding backend symmetry only; implementation details live in the `.cpp`.
