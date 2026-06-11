# Research: sources/lttng-modules/src/lttng-tracker-id.c

Source group: `group-007309-ade8bfdb22c1`
Grouped report: `Docs/researches/groups/group-007309-ade8bfdb22c1_research.md`

## `sources/lttng-modules/src/lttng-tracker-id.c`
RCU-friendly ID tracker used for PID/VPID/UID/GID-style session filters. It maintains a hash table of integer IDs with concurrent read-side lookup from probe fast paths.

Important symbols:
`lttng_id_tracker_lookup()` is the read-mostly RCU lookup.
`lttng_id_tracker_add()` lazily allocates the backing `lttng_kernel_id_tracker_rcu`, checks uniqueness, and inserts with `hlist_add_head_rcu()`.
`lttng_id_tracker_del()` removes an entry and waits with `synchronize_trace()` before freeing.
`lttng_id_tracker_empty_set()` swaps in an empty table and destroys the old one after a grace period.

Dependencies and integration:
The caller must serialize updates, currently via the global sessions mutex per comment. Probes like uprobes use `lttng_id_tracker_lookup()` to gate event emission by process/user identity.

Risks/study notes:
Deletion uses a heavyweight full grace-period sync per entry because nodes omit `rcu_head`; good for simplicity, bad if churn is high. `lttng_id_tracker_destroy()` only does anything when `lf->p` is non-NULL; callers must still free `priv` via `fini()`. Negative IDs are not rejected here.
