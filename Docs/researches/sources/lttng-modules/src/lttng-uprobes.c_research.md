# Research: sources/lttng-modules/src/lttng-uprobes.c

Source group: `group-007309-ade8bfdb22c1`
Grouped report: `Docs/researches/groups/group-007309-ade8bfdb22c1_research.md`

## `sources/lttng-modules/src/lttng-uprobes.c`
User-space probe integration. It creates LTTng events for uprobes, registers callsites against inode+offset pairs, and emits recorder/notifier/counter activity when user-space instruction pointers are hit.

Important symbols:
`lttng_uprobes_event_handler_pre()` is the uprobe callback; it filters on event/channel/session enablement and on all configured ID trackers, then emits either a ring-buffer payload containing `ip`, a notification, or a counter hit.
`lttng_create_uprobe_event()` builds a runtime event descriptor with a single `ip` field.
`get_inode_from_fd()` resolves and references the probed file’s inode.
`lttng_uprobes_add_callsite()` allocates a handler, copies the offset from user space, and registers the uprobe with version-specific kernel APIs.

Dependencies and integration:
Depends on `struct lttng_uprobe_handler` and `event->priv->u.uprobe` storage defined elsewhere. Version guards handle changed uprobe handler signatures and registration/unregistration APIs in kernels 6.12/6.13+.

Risks/study notes:
Uses `copy_from_user()` for offset and returns `-1` on some registration failures instead of preserving kernel errno. Event descriptors are heap-allocated per event and must be freed by `lttng_uprobes_destroy_event_private()`. The handler explicitly notes counter hits need `rcu_read_lock_sched_notrace()` because uprobes run with preemption enabled.
